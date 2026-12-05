[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 6: Lightweight Ticketing Frontend

The frontend lives in `ticketing/web/`, uses native HTML, CSS, and JavaScript, and calls the same-origin FastAPI endpoints directly.
It has a blue theme and currently no brand name or logo. It requires no Node build, additional frontend container, online fonts, or icon library.

## Opening and deploying

From the repository root after completing stage-five configuration:

```bash
docker compose up -d --build --wait --wait-timeout 120 api
```

Open `http://127.0.0.1:8000/`. Existing `/docs` and `/openapi.json` routes remain available.
The host port follows `API_PORT` in `.env`, defaulting to 8000. PostgreSQL still listens only on the local host.
For a first deployment, copy the environment example, start PostgreSQL, and run db-admin initialization and demo data first. See README for the complete commands.

## Using the website

1. In Discover Events, search by event or venue name and choose a session.
2. View actual seats and prices and select available seats. The total updates exactly with your selection. Sold seats or seats held by others cannot be selected.
3. Log in or register through Login / Register. Registration requires a password of 10–128 characters and automatically logs in after success.
4. Confirm the reservation, open My Orders, and choose Pay before the countdown ends.
5. Confirm simulated payment and view electronic tickets. No real charge occurs.
6. Before the session starts, request a full-order simulated refund, enter a reason, and confirm. Original tickets become invalid and seats are available again.
7. Pending orders can also be cancelled directly. Filter orders by pending, paid, refunded, or closed status.
8. Log out to revoke the current login token and clear personal order information from the page.

Order details display actual event names, venues, start times, seat codes, ticket numbers, and status history. Users can still view historical orders after an event is taken off sale.
The page generates request UUIDs for reservations, payments, and refunds automatically; users do not enter database IDs or tokens.
Inventory and orders refresh periodically while the page is visible. The countdown is a hint; the database transaction makes the final decision about payment eligibility.

## Simplified Chinese / Traditional Chinese / English

Language selectors are available in the page's upper-right corner and inside dialogs, supporting Simplified Chinese, Traditional Chinese, and English.
Switching updates navigation, forms, order states, tickets, dates, and frontend messages while preserving selected seats and entered content.
The browser saves the preference across refreshes. Switching within the current page also works when storage is disabled.
Event names, venue names, descriptions, usernames, and user-entered content remain unchanged rather than being translated automatically.
Date formatting follows the language, while the timezone remains Beijing time and the currency remains CNY.

The preference uses the separate localStorage key `ticketing.language`; passwords and login tokens are not stored there.
All translations are in `ticketing/web/i18n.mjs`, without an online translation or font service.
See the [three-language verification record](../verification/web-i18n.md).

## Login and error handling

The login token stays in the current page's memory, not localStorage, sessionStorage, or cookies.
Refreshing or closing the page requires logging in again; existing server sessions still follow their one-hour expiry. Explicit logout revokes the current session immediately.
Accounts continue using stage-five Argon2id password hashes and revocable tokens.
Frontend validation does not replace server authorization. Every order endpoint still derives the user from the login token.

While a request's result is unconfirmed, repeating the same action with the same content reuses its UUID within the page, preventing duplicate operations on network retries.
Refreshing clears request IDs from memory. If a result was uncertain before refreshing, inspect your orders before proceeding.
The page provides understandable feedback for seat contention, expired login, and database/network failures.
If registration succeeds but automatic login does not finish, it switches to the login form rather than encouraging another registration attempt against the existing account.

Amounts are summed as integer cents using BigInt to avoid floating-point error. Payment submissions still use the server's saved order-price snapshot.
API text such as event titles, venues, usernames, and ticket numbers is escaped before insertion into HTML.
The static page permits only same-origin scripts, styles, and network requests, with CSP and nosniff headers and no online script dependencies.

## Code responsibilities

| File | Contents |
|---|---|
| ticketing/web/index.html | Page structure, forms, and dialogs |
| ticketing/web/styles.css | Blue theme and desktop/mobile layouts |
| ticketing/web/app.js | API calls, seat selection, login, orders, and interaction feedback |
| ticketing/web/i18n.mjs | Three-language dictionary, date formatting, and language preference |
| ticketing/web/lib.mjs | Exact amounts, text escaping, request ID reuse, and countdowns |
| ticketing/api.py | Root page, static assets, and the existing API |
| ticketing/booking.py / schemas.py | Order display fields, retaining original price snapshots |

No migration is added or changed. Static files live inside the Python package and are included through the existing Dockerfile COPY.
The API, frontend, and three-language switching are merged into `main`; first deployments can use README's default clone command.

## Verification

```bash
docker compose run --rm --build tests
```

Development machines with Node.js can also run:

```bash
node --check ticketing/web/app.js
node --test tests/js/web.test.mjs tests/js/i18n.test.mjs
```

Node is needed only for frontend development checks, not for running the page or deploying with Docker.
Actual browser verification covers login, seat selection, reservations, payments, tickets, refunds, repurchase, cancellation, filtering, search, and logout.
See the [stage 6 verification record](../verification/stage6.md).

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第六阶段：轻量购票前端

前端位于 `ticketing/web/`，采用原生 HTML、CSS、JavaScript，直接调用同源 FastAPI 接口。
页面使用蓝色主题，暂不设置品牌名称或 logo。无需 Node 构建、额外前端容器、在线字体或图标库。

## 打开与部署

在已完成第五阶段配置的仓库根目录执行：

```bash
docker compose up -d --build --wait --wait-timeout 120 api
```

浏览器访问 `http://127.0.0.1:8000/`。原有 `/docs` 和 `/openapi.json` 继续可用。
宿主机端口以 `.env` 的 API_PORT 为准，默认 8000。数据库仍只监听本机。
首次部署仍需复制环境示例、启动 PostgreSQL、运行 db-admin 初始化和 demo，完整命令见 README。

## 页面操作

1. 在“发现活动”中按活动名或场馆搜索，并选择某个场次。
2. 查看实际座位和票价，点击可选座位；金额随选择精确汇总。已售或他人占用的座位不可选择。
3. 使用“登录 / 注册”登录或注册新账号。注册密码为 10～128 字符，注册成功后自动登录。
4. 点击“确认下单”，进入“我的订单”，在倒计时结束前选择“去支付”。
5. 确认模拟支付后查看电子票。当前不会发生真实资金扣款。
6. 开场前可以申请整单全额模拟退款，填写原因并确认；原电子票失效，座位重新可售。
7. 待支付订单也可以直接取消。订单可按待支付、已支付、已退款和已关闭筛选。
8. 使用“退出”撤销当前登录令牌，并清空页面上的个人订单信息。

订单详情展示真实活动名称、场馆、开场时间、座位编号、票号和状态历史；活动下架后仍能查看自己的历史订单。
下单、支付和退款的请求 UUID 由页面自动生成，用户不用填写数据库编号或令牌。
库存及订单在页面可见时周期刷新；倒计时仅用于提示，是否可以支付最终由数据库事务判定。

## 简 / 繁 / English

页面右上角和各个弹窗内都有语言选择器，支持简体中文、繁體中文与 English。
切换后，导航、表单、订单状态、电子票、日期及前端提示会同步更新；已选座位和填写内容会保留。
浏览器保存语言偏好，刷新后仍使用上次选择；禁用存储时也能在当前页面切换。
活动名、场馆名、描述、用户名及用户填写内容保留原文，不自动翻译。
日期格式随语言改变，时区仍为北京时间，币种仍为人民币。

语言偏好使用独立的 localStorage 键 ticketing.language，不保存登录令牌或密码。
所有词条集中在 ticketing/web/i18n.mjs，不依赖在线翻译或字体服务。
验证记录见 [三语切换验证](../verification/web-i18n.md)。

## 登录与错误处理

登录令牌只保留在当前页面内存，不存入 localStorage、sessionStorage 或 Cookie。
刷新或关闭页面后需要重新登录，服务端已有会话仍按一小时有效期管理；主动退出立即撤销当前会话。
账号仍使用第五阶段的 Argon2id 密码哈希和可撤销令牌机制。
前端校验不能代替服务端权限检查，所有订单接口继续从登录令牌识别用户。

请求结果未确认时，同一动作和内容在当前页面复用原 UUID，避免网络重试重复创建支付或退款。
页面刷新会清除内存中的请求编号；若刷新前结果不确定，应先查看自己的订单再继续。
座位竞争、登录过期、数据库或网络不可用时，页面显示可理解的反馈。
注册成功但自动登录未完成时，会切换为登录表单，避免重试注册覆盖已有账号。

金额按“分”使用 BigInt 汇总，避免浮点误差；提交支付仍使用服务器订单价格快照。
活动标题、场馆、用户名、票号等来自接口的文本在进入 HTML 前转义。
静态页面仅允许同源脚本、样式和网络请求，响应设置 CSP 与 nosniff；没有在线脚本依赖。

## 代码分工

| 文件 | 内容 |
|---|---|
| ticketing/web/index.html | 页面结构、表单和对话框 |
| ticketing/web/styles.css | 蓝色主题、桌面及手机适配 |
| ticketing/web/app.js | 接口调用、选座、登录、订单与交互反馈 |
| ticketing/web/i18n.mjs | 三语词典、日期格式及语言偏好 |
| ticketing/web/lib.mjs | 精确金额、文本转义、请求编号复用与倒计时 |
| ticketing/api.py | 根路径页面、静态资源以及现有 API |
| ticketing/booking.py / schemas.py | 订单展示字段，价格仍使用原快照 |

没有新增数据库迁移，也没有修改旧迁移。静态文件在 Python 包目录内，会随现有 Dockerfile 的 COPY 一并进入镜像。
API、轻量前端与三语切换一并合入 `main`，首次部署使用 README 中的默认克隆命令即可。

## 验证

```bash
docker compose run --rm --build tests
```

有 Node.js 的开发电脑还可运行：

```bash
node --check ticketing/web/app.js
node --test tests/js/web.test.mjs tests/js/i18n.test.mjs
```

Node 仅用于前端开发检查，运行页面和 Docker 部署不需要安装 Node。
浏览器实际验证覆盖登录、选座、下单、支付、电子票、退款、重新购票、取消、筛选、搜索和退出。
记录见 [第六阶段验证](../verification/stage6.md)。
