[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 5: FastAPI, Authentication, and Order Authorization

This stage exposes the existing Python transaction services through HTTP. FastAPI receives and validates requests, then calls the original reservation, simulated payment, and refund transactions.
PostgreSQL remains the database, and Docker Compose adds an `api` service.

## Start the API and open its documentation

After cloning, run this from the repository root. Keep an existing `.env` instead of overwriting it:

```bash
cp .env.example .env
docker compose up -d --wait --wait-timeout 120 postgres
docker compose run --rm --build db-admin
docker compose run --rm db-admin demo
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

To upgrade an existing stage-four environment:

```bash
docker compose stop reservation-worker
docker compose run --rm --build db-admin
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

Open `http://127.0.0.1:8000/docs`. The interface definition is at `/openapi.json`, with alternative documentation at `/redoc`.
By default the API binds only to the local host. If the port is occupied, add `API_PORT=8001` to `.env`, recreate the api service, and use that port in the URL.
Containers access `http://api:8000`, not the host's mapped port.
Swagger UI loads its scripts from a CDN by default, so the browser must be able to access that CDN. The HTTP API and OpenAPI JSON themselves do not depend on the browser CDN.

## Complete a purchase in Swagger UI

1. Expand `POST /auth/register`, click **Try it out**, and submit an email, display name, and password of 10–128 characters.
2. Log in with `POST /auth/login` and copy the returned `access_token`.
3. Click **Authorize** and paste the token. The HTTPBearer input accepts the token alone, without the `Bearer ` prefix.
4. Query `GET /sessions` and choose a future session. Query `GET /sessions/{session_id}/seats` and choose AVAILABLE inventory.
5. Call `POST /orders` with the session, inventory ID list, and a new UUID. Record the returned order ID and total.
6. Call `POST /orders/{order_id}/payments` with that total as a string and a new UUID. The default simulated result is success.
7. Query the order to see PAID status and valid electronic tickets for the SOLD inventory.
8. Call `POST /orders/{order_id}/refunds` with a reason and a new UUID to request a full-order refund before the session starts.
9. Query the order and inventory to confirm the old tickets are REFUNDED and inventory is AVAILABLE. Finish with `POST /auth/logout`.

Generate a UUID with `python -c 'import uuid; print(uuid.uuid4())'`. Supply a new actual UUID in Swagger's UUID fields.
Retries of the same operation reuse the original UUID. After simulating a failed payment or refund, use a new UUID for a subsequent successful attempt.

You can also run the repeatable HTTP demo entirely inside Docker, without Python on the host:

```bash
docker compose run --rm --entrypoint python app scripts/api_demo.py --base-url http://api:8000
```

The script generates random passwords for two new demo users and verifies failed payment, successful ticket issuance, refund, resale, and replay of an old refund.
It refunds the final order to release its seats and logs out both sessions. Demo users, orders, tickets, and transaction history remain; passwords and tokens are not printed.
On exceptions, it also attempts to cancel or refund the orders it created. It exits if two seats are unavailable rather than overwriting existing reservations.
In Conda, run `python scripts/api_demo.py` directly. Add `--output /path/to/demo.json` to save a verification record without login credentials.

## Endpoint reference

| Method and path | Purpose | Authentication required |
|---|---|---|
| GET /health/live | Process liveness | No |
| GET /health/ready | Database connectivity and migration 005 readiness | No |
| POST /auth/register | Register a regular user | No |
| POST /auth/login | Log in and obtain a token | No |
| GET /auth/me | Read the current user | Yes |
| POST /auth/logout | Revoke the current token; returns 204 | Yes |
| GET /activities | Published events with future sessions open for sale | No |
| GET /sessions | Future sessions for sale, optionally filtered by activity_id | No |
| GET /sessions/{session_id}/seats | Session inventory, prices, and status | No |
| POST /orders | Reserve seats; returns 201 for both initial and idempotent requests | Yes |
| GET /orders | List the current user's orders | Yes |
| GET /orders/{order_id} | Own order details, tickets, payment/refund attempts, and history | Yes |
| POST /orders/{order_id}/cancel | Cancel the current user's pending order | Yes |
| POST /orders/{order_id}/payments | Simulate payment success or failure locally | Yes |
| POST /orders/{order_id}/refunds | Simulate a full-order refund before the session starts | Yes |

Lists use `limit` and `offset`, with a maximum page size of 100. Events, sessions, and orders default to 20 per page; inventory defaults to 100.
Public inventory responses do not expose reservation holders, order ownership, or user profiles.
A separate worker handles expiration cleanup; there is no public HTTP cleanup endpoint.

## Requests and responses

Example order body; use IDs from actual queries:

```json
{
  "session_id": 13,
  "inventory_ids": [19, 20],
  "request_id": "9379db65-8ed5-4fbd-a0c8-d69fd7ef93c1"
}
```

There is no `user_id`: identity comes from `Authorization: Bearer <access_token>`.
Registration creates only CUSTOMER users and rejects extra fields such as a role or user ID.
Orders, payments, and refunds require UUID idempotency keys. HTTP reservations use the normal ten-minute hold; the CLI's short-hold demo option is not exposed.
Amount inputs and outputs are decimal strings, such as `"220.00"`, to avoid client floating-point errors. Refund amounts come from the original payment.

Payments and refunds default to `outcome: "SUCCEEDED"`; set `"FAILED"` to record a simulated failure.
HTTP 200 means the operation was processed. Inspect `payment.status` / `refund.status` and the order state to determine business success.
A payment after expiration can return HTTP 200, `payment: null`, and EXPIRED when it commits inventory release. If the worker already cleaned up the order, payment returns 409.

Errors use this structure without echoing the original request, passwords, or database connection details. The example retains the server's original Chinese message:

```json
{"error": {"code": "not_found", "message": "订单不存在"}}
```

| Status | Meaning |
|---|---|
| 401 | Not logged in, wrong password, invalid/expired/revoked token, or inactive user |
| 404 | Resource not found; another user's order returns the same result |
| 409 | Inventory, order state, payment amount, idempotency conflict, or duplicate email |
| 422 | Invalid parameter type, format, range, or extra fields |
| 429 | Temporary lockout after five consecutive login failures; Retry-After: 60 |
| 503 | Database temporarily unavailable or migrations not ready |

## Authentication internals

Migration 005 adds `auth_credential` and `auth_session`, bringing the total to fourteen business/authentication tables plus the migration registry.
Passwords are stored as Argon2id hashes through pwdlib, never as plaintext.
Login generates a URL-safe token from 32 random bytes and returns it only in that login response. The database stores its SHA256 digest.
Tokens last one hour. Every request checks expiry, revocation, and user status. Logout immediately revokes the current token while preserving sessions on other devices.
Five consecutive incorrect passwords lock the account for one minute. The failure count commits before the error response; successful login resets it.

Existing CLI users have profiles but no automatically generated passwords. Registration cannot overwrite or take over those emails; API demos should register new accounts.
This stage does not implement email verification, password recovery, refresh tokens, administrator user management, or physical cleanup of expired sessions.
The local teaching deployment uses loopback access. A future public deployment requires HTTPS, ingress rate limits, and appropriate operational configuration.

## Code responsibilities and verification

| File | Responsibility |
|---|---|
| ticketing/api.py | Routes, authentication dependencies, resource ownership, and mapping errors to HTTP |
| ticketing/schemas.py | Strict input validation and explicit public response fields |
| ticketing/auth.py | Registration, password checking, sessions, logout, and login failure counts |
| ticketing/booking.py / payment.py | Existing transaction logic and concurrency protection |
| migrations/005_api_auth.sql | New tables, foreign keys, indexes, and row-shape constraints |
| tests/python/test_api.py | Real database and HTTP contract integration tests |
| scripts/api_demo.py | Complete demo through an actual network port |

The API uses synchronous routes so FastAPI runs synchronous Psycopg operations in its thread pool instead of blocking the event loop inside async routes.
The database account receives the required INSERT/UPDATE permissions but still cannot create tables, delete transaction records, or change user roles.
API startup does not run administrator migrations automatically. Run db-admin first; CLI commands remain available.

```bash
docker compose run --rm --build tests
```

For Conda development, run `python -m pip install -r requirements.txt` and configure host database connection variables as described in the [Conda guide](../development/conda.md).
Then run `python -m uvicorn ticketing.api:app --host 127.0.0.1 --port 8001` to avoid conflicting with the container's mapped port 8000.
The root path `/` now serves the lightweight frontend; see the [website guide](../web/06_web.md). Real payments, ticket scanning, and the warehouse are not included in this API stage.

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第五阶段：FastAPI 接口、登录与订单权限

本阶段把既有 Python 交易服务提供为 HTTP 接口。FastAPI 接收并校验请求，然后调用原来的锁座、模拟支付和退款事务。
数据库继续使用 PostgreSQL，Docker Compose 增加 `api` 服务。

## 先启动并打开文档

首次克隆后，在仓库根目录执行（已有 `.env` 时保留）：

```bash
cp .env.example .env
docker compose up -d --wait --wait-timeout 120 postgres
docker compose run --rm --build db-admin
docker compose run --rm db-admin demo
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

已有第四阶段环境升级：

```bash
docker compose stop reservation-worker
docker compose run --rm --build db-admin
docker compose --profile workers up -d --wait --wait-timeout 120 api reservation-worker
```

浏览器打开 `http://127.0.0.1:8000/docs`。接口定义在 `/openapi.json`，备用文档在 `/redoc`。
API 默认只绑定本机地址。端口占用时，在 `.env` 增加 `API_PORT=8001` 后重建 api 服务，并改用对应网址。
容器之间访问 `http://api:8000`，不使用宿主机映射端口。
Swagger UI 页面默认从 CDN 加载脚本，浏览器需要能访问该 CDN；HTTP 接口和 OpenAPI JSON 本身不依赖浏览器 CDN。

## 在 Swagger UI 中完成一次购票

1. 展开 `POST /auth/register`，点击 **Try it out**，填写邮箱、显示名称和 10～128 字符密码，再执行。
2. 使用 `POST /auth/login` 登录，复制结果中的 `access_token`。
3. 点击页面的 **Authorize**，粘贴令牌并授权；HTTPBearer 输入框只粘贴令牌，不加 `Bearer ` 前缀。
4. 查询 `GET /sessions`，选择未来场次；再查询 `GET /sessions/{session_id}/seats`，选择 AVAILABLE 库存。
5. 调用 `POST /orders`，填写场次、库存编号列表和新的 UUID。记录返回的订单编号与总额。
6. 调用 `POST /orders/{order_id}/payments`，金额使用返回的总额字符串，并提供新的 UUID；默认模拟成功。
7. 查询订单，可以看到 PAID、SOLD 对应的有效电子票。
8. 调用 `POST /orders/{order_id}/refunds`，填写原因和新的 UUID，完成开场前整单全额退款。
9. 查询订单及库存，确认旧票 REFUNDED、库存 AVAILABLE。最后调用 `POST /auth/logout` 退出。

生成 UUID：`python -c 'import uuid; print(uuid.uuid4())'`。Swagger 的 UUID 字段需要自行填入新的实际值。
同一操作重试复用原 UUID；支付或退款模拟失败后，要重新尝试成功需更换 UUID。

也可完全在 Docker 内运行可重复的实际 HTTP 演示，无需本机 Python：

```bash
docker compose run --rm --entrypoint python app scripts/api_demo.py --base-url http://api:8000
```

脚本为两个新演示用户生成随机密码，完成失败支付、成功出票、退款、重售和旧退款重放验证。
结束时退款释放本次座位并退出两个会话；保留演示用户、订单、电子票和交易历史，不输出密码或令牌。
异常时也尽量取消或退款本次创建的订单。没有两个可用座位时退出，不覆盖已有占用。
Conda 环境可直接执行 `python scripts/api_demo.py`；可加 `--output /path/to/demo.json` 保存不含登录凭据的验证记录。

## 接口清单

| 方法和路径 | 用途 | 是否登录 |
|---|---|---|
| GET /health/live | 进程存活 | 否 |
| GET /health/ready | 数据库连接及 005 迁移就绪 | 否 |
| POST /auth/register | 注册普通用户 | 否 |
| POST /auth/login | 登录获取令牌 | 否 |
| GET /auth/me | 查看当前用户 | 是 |
| POST /auth/logout | 撤销当前令牌，返回 204 | 是 |
| GET /activities | 有未来开售场次的已发布活动 | 否 |
| GET /sessions | 未来可售场次，可按 activity_id 筛选 | 否 |
| GET /sessions/{session_id}/seats | 场次库存、票价、状态 | 否 |
| POST /orders | 下单锁座，首次和幂等重试均返回 201 | 是 |
| GET /orders | 当前用户的订单列表 | 是 |
| GET /orders/{order_id} | 当前用户订单详情、票、支付退款尝试和历史 | 是 |
| POST /orders/{order_id}/cancel | 取消当前用户待支付订单 | 是 |
| POST /orders/{order_id}/payments | 本地模拟支付成功或失败 | 是 |
| POST /orders/{order_id}/refunds | 开场前整单全额模拟退款 | 是 |

列表使用 `limit` 和 `offset`，每页最多 100 条，默认活动/场次/订单 20 条，库存 100 条。
公共库存不返回占座者、订单归属或用户资料。
后台过期清理由独立 worker 执行，没有公开的 HTTP 清理接口。

## 请求与响应约定

下单体示例（编号以实际查询为准）：

```json
{
  "session_id": 13,
  "inventory_ids": [19, 20],
  "request_id": "9379db65-8ed5-4fbd-a0c8-d69fd7ef93c1"
}
```

这里没有 `user_id`：用户由 `Authorization: Bearer <access_token>` 决定。
注册只能创建 CUSTOMER，不接受指定角色、用户编号等额外字段。
下单、支付、退款要求 UUID 幂等编号；HTTP 端固定使用正常十分钟锁座，不开放 CLI 的短锁定演示参数。
金额输入、输出均使用十进制字符串，例如 `"220.00"`，避免客户端浮点误差；退款金额由原支付记录决定。

支付和退款默认 `outcome: "SUCCEEDED"`，改为 `"FAILED"` 可记录模拟失败。
HTTP 200 表示该操作已处理，业务是否成功还要查看 `payment.status` / `refund.status` 和订单状态。
超时后支付可能返回 HTTP 200、`payment: null` 和 EXPIRED，表示提交了过期释放；若 worker 已先清理则返回 409。

错误统一为以下结构，不回显请求原文、密码或数据库连接细节：

```json
{"error": {"code": "not_found", "message": "订单不存在"}}
```

| 状态码 | 含义 |
|---|---|
| 401 | 未登录、密码错误、令牌无效/过期/已撤销或用户停用 |
| 404 | 资源不存在；他人的订单也返回相同结果 |
| 409 | 库存、订单状态、支付金额、请求幂等冲突或重复邮箱 |
| 422 | 参数类型、格式、范围或额外字段不合法 |
| 429 | 连续五次登录失败后临时锁定，Retry-After: 60 |
| 503 | 数据库暂时不可用或迁移未就绪 |

## 登录如何工作

005 迁移新增 `auth_credential` 和 `auth_session`，共十四张业务与认证表，另有迁移登记表。
密码经 pwdlib 的 Argon2id 算法哈希保存，不保存明文。
登录产生 32 个随机字节的 URL 安全令牌，只在登录响应中返回一次；数据库保存其 SHA256 摘要。
令牌有效期一小时，每次请求核对有效期、撤销状态和用户状态；退出立即撤销当前令牌，其他设备会话保留。
连续五次密码错误会锁定该账号一分钟，失败计数在错误返回前提交；成功登录清零。

已有 CLI 用户只有资料，没有自动生成的密码。注册不能覆盖或接管这些邮箱；API 演示应注册新账号。
本阶段未实现邮箱验证、忘记密码、刷新令牌、后台用户管理和过期会话物理清理。
本机教学部署通过回环地址访问。若以后部署公网，需要 HTTPS、入口限流及相应运维配置。

## 代码分工与验证

| 文件 | 职责 |
|---|---|
| ticketing/api.py | 路由、认证依赖、资源归属、错误到 HTTP 的映射 |
| ticketing/schemas.py | 严格输入校验与明确的公开响应字段 |
| ticketing/auth.py | 注册、密码校验、会话、退出及登录失败计数 |
| ticketing/booking.py / payment.py | 继续负责原交易事务和并发保护 |
| migrations/005_api_auth.sql | 新表、外键、索引和数据形状约束 |
| tests/python/test_api.py | 真实数据库和 HTTP 契约集成测试 |
| scripts/api_demo.py | 实际网络端口上的完整演示 |

API 使用同步路由，让 FastAPI 在线程池执行同步 Psycopg 操作，避免在 async 路由里阻塞事件循环。
数据库账号新增所需的 INSERT/UPDATE 权限，仍无建表、删除交易记录或修改用户角色权限。
API 启动不自动执行管理员迁移，应先运行 db-admin；CLI 命令保持可用。

```bash
docker compose run --rm --build tests
```

Conda 开发先执行 `python -m pip install -r requirements.txt`，再按 [Conda 文档](../development/conda.md) 设置本机数据库连接变量。
随后可运行 `python -m uvicorn ticketing.api:app --host 127.0.0.1 --port 8001`，避免与容器映射的 8000 冲突。
根路径 `/` 已提供轻量购票前端，操作说明见 [网页使用说明](../web/06_web.md)。当前不包含真实支付、检票或数仓。
