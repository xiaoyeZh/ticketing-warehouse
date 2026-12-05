[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 3: Orders, Reservations, Cancellations, and Expiration

This stage implements a runnable transaction flow for orders awaiting payment. Payments, sold inventory, electronic tickets, and refunds follow in the next stage.
The entry point is a Python CLI in Docker. FastAPI later calls the same `BookingService` directly.

## Additions in this stage

| File or directory | Purpose |
|---|---|
| `migrations/003_booking_orders.sql` | Three transaction tables, inventory reservation fields, and relationship constraints |
| `ticketing/booking.py` | Transactions for reservations, cancellation, queries, and expiration cleanup |
| `ticketing/bootstrap.py` | Migration tracking, a restricted application account, and repeatable demo data |
| `ticketing/__main__.py` | CLI entry point and background cleanup loop |
| `tests/python/test_booking.py` | Real database integration and concurrency tests in isolated databases |
| `Dockerfile`, `requirements.txt` | Pinned Python runtime and dependencies |

At this stage there are nine business tables and the migration-tracking table `schema_migration`.

## Table relationships

```mermaid
erDiagram
    APP_USER ||--o{ BOOKING_ORDER : creates
    ACTIVITY_SESSION ||--o{ BOOKING_ORDER : has
    BOOKING_ORDER ||--|{ BOOKING_ITEM : contains
    SESSION_SEAT ||--o{ BOOKING_ITEM : historical_reservations
    BOOKING_ORDER ||--o{ ORDER_STATUS_HISTORY : state_changes
    BOOKING_ORDER |o--o{ SESSION_SEAT : current_holds
```

### booking_order

| Field | Meaning |
|---|---|
| `order_id` | Automatically generated internal ID |
| `order_no` | Unique order number shown externally |
| `user_id` | Buyer |
| `session_id` | The single session covered by this order |
| `request_id` | User-scoped idempotency UUID |
| `total_amount` | Sum of item prices, stored as NUMERIC(14,2) |
| `status` | PENDING / CANCELLED / EXPIRED |
| `expires_at` | Payment deadline |
| `created_at` / `updated_at` | Creation and modification times |

`UNIQUE(user_id, request_id)` identifies a network retry as the same request.
The same request may reorder the seat list but cannot change the session or set of seats.
If the original order is cancelled or expired, the same `request_id` still returns that order. A new purchase needs a new `request_id`.

### booking_item

Each row represents one session seat in an order. Main fields: `item_id`, `order_id`, `session_id`, `session_seat_id`, `unit_price`, and `created_at`.
Two composite foreign keys ensure that the order, item, and inventory belong to the same session.
`unit_price` is the price snapshot taken at reservation time; later changes to the inventory price do not change the order.
An order cannot contain the same inventory twice. After cancellation, that inventory may appear in a different order's historical items.

### order_status_history

Records `order_id`, `from_status`, `to_status`, `reason`, `actor_user_id`, and `changed_at`.
Creation records a transition from a null state to PENDING. Terminal transitions go from PENDING to CANCELLED or EXPIRED.
Each transition is recorded once; repeated cancellation or cleanup does not duplicate history.

### New session_seat fields

- `locked_order_id`: the order currently holding the inventory.
- `locked_until`: the hold deadline, synchronized with the order deadline calculated by the service.
- `status` now permits AVAILABLE and LOCKED.

Table CHECK constraints require both hold fields to be null for AVAILABLE and non-null for LOCKED.
A composite foreign key requires the holding order and inventory to share a session, preventing cross-session holds.

The database enforces primary/foreign keys, uniqueness, amount ranges, and hold-field shapes. Service transactions enforce the order/item total, complete state transitions, and synchronized deadlines.
Call `BookingService` for transaction workflows instead of bypassing them with isolated UPDATE statements.

## Reservation transaction sequence

```text
Check user and sales conditions
    ↓
Claim idempotency key and create a pending order
    ↓
Sort by inventory ID and SELECT ... FOR UPDATE
    ↓
Verify all inventory exists, matches the session, is available, and has enabled physical seats
    ↓
Read the database clock again and calculate the deadline and amount
    ↓
Write price-snapshot items, inventory holds, and initial history
    ↓
COMMIT; database row locks are released, inventory remains LOCKED
```

In Python, leaving `with conn.transaction():` commits the transaction; an exception rolls it back.
Even failures after item insertion or inventory updates cannot leave a partial order or partial holds.
Each order accepts 1–50 distinct inventory IDs. Holds default to 600 seconds and cannot extend beyond the session start.

## Two different kinds of locks

| Mechanism | Lifetime | Purpose |
|---|---|---|
| PostgreSQL row lock | While the reservation transaction executes | Prevent concurrent requests from interleaving checks and updates |
| Inventory LOCKED state | From commit until the payment waiting period ends | Persistently identify which pending order holds the seat |

The buyer's ten-minute waiting period does not require an open database transaction or connection.
Multi-seat requests acquire inventory locks in primary-key order. Cancellation and release consistently lock the order before its inventory.
Connections have a five-second lock timeout and a thirty-second statement timeout. Timeout failures roll back; callers can retry using the original `request_id`.

## Cancellation, cleanup, and retries

Cancellation first locks the order and checks its buyer. An unexpired pending order becomes CANCELLED; an expired one becomes EXPIRED.
Terminal orders return their current result without touching inventory again.
Release updates only rows whose `locked_order_id` still points to this order, clears the hold fields, and appends one terminal-state history entry.

Cleanup scans expired PENDING orders and uses `FOR UPDATE SKIP LOCKED` to skip orders being handled elsewhere.
Unexpired orders are unaffected. Cleanup or cancellation of the holding order releases expired inventory; creating a reservation does not silently reassign another order's hold.
If item counts and actually held inventory disagree, the operation rolls back with an error rather than releasing the wrong seats.

## Deployment and migrations

Keep the existing database password when updating `.env`; add `TICKETING_APP_PASSWORD` as shown in `.env.example`.
This setting has already been generated for the local installation. Do not overwrite `.env` with a fresh copy.

```bash
docker compose up -d --wait --wait-timeout 120 postgres
docker compose run --rm --build db-admin
docker compose run --rm db-admin demo
docker compose run --rm app catalog
```

`db-admin` uses the initialization administrator for migrations and demo data only.
`app` and `reservation-worker` use `ticketing_app`, with query access, transaction-table inserts, order/inventory updates, and sequence usage. They cannot create tables or delete transaction records.
There is no login API in this stage. The CLI `user` argument represents the local demo caller; a future API must obtain that identity from authentication context.

### Migration tracking

An empty database applies 001 → 002 → 003 and records each file's SHA-256.
An existing local database first validates the known fields, triggers, and main constraints of 001/002, registers them, and applies 003. Existing tables are not rebuilt and historical sessions are not moved.
This is a compatibility path for this project's early manual migrations, not an automatic repair tool for arbitrary unknown databases.
Repeated initialization skips matching versions. Modifying a registered file causes an error; schema changes need a new migration.
Each migration and its tracking record commit together. A database advisory lock serializes migration execution.

## Demo workflow

First inspect the `user_id`, `session_id`, and `session_seat_id` values returned by `catalog`.
New demos use two regular users, a separate published event, and future sessions open for sale, while preserving the historical October 30/31 sessions.
Repeated `demo` runs reuse future sessions without resetting orders, inventory state, or prices. If none remain in the future, two sessions are created for the following seven-day period.
You can also specify a start time explicitly: `docker compose run --rm db-admin demo --start 2026-12-01T19:00:00+08:00`.

Replace these placeholders with the actual IDs shown by `catalog`:

```bash
docker compose run --rm app reserve --user USER_ID --session SESSION_ID --seats INVENTORY_ID_A INVENTORY_ID_B
docker compose run --rm app order --user USER_ID --order ORDER_ID
docker compose run --rm app cancel --user USER_ID --order ORDER_ID
```

`--seats` accepts `session_seat_id`, not the physical `seat_id`.
To test retries, use the same `--request-id` UUID on the initial and subsequent `reserve` calls.

For a quick expiration demo, use `reserve ... --hold-seconds 2`, then run cleanup once or start the background worker:

```bash
docker compose run --rm app expire
docker compose --profile workers up -d --build reservation-worker
docker compose logs --tail=20 reservation-worker
docker compose stop reservation-worker
```

The worker processes a cleanup batch every five seconds, and multiple cleanup instances can run concurrently. A failed batch rolls back, records the error type, and is retried on a later loop iteration.

## Tests and evidence

```bash
docker compose run --rm --build tests
```

The test service uses the administrator to create a randomly named `ticketing_test_*` database, applies migrations, and invokes real transactions through the restricted application account. It removes only that test database afterward.
The business database and existing records are not cleared. Coverage includes:

- Two-seat orders, price snapshots, idempotent retries, and conflicting requests.
- Complete rollback when some inventory is unavailable or a failure is injected at transaction end.
- Seat contention between two independent connections and concurrent retries with the same `request_id`.
- Retried cancellation cannot release a newer order's inventory; other users cannot read or cancel an order.
- Expired and unexpired orders, cancellation/cleanup races, and new reservations after release.
- Sales/account conditions, cross-session relationships, and orphaned-hold constraints.
- CLI entry points, one worker iteration, restricted permissions, repeated migrations, legacy schema adoption, and repeatable demo data.

Concurrency tests make the first transaction hold an inventory lock before starting a second independent connection.
They wait until `pg_stat_activity` and `pg_blocking_pids()` show the second connection in a Lock wait, then commit the first transaction. This verifies overlapping work rather than sequential requests.
For seat contention, one order succeeds and one gets a business failure. Concurrent identical requests return the same order.
Actual results and logs are in `docs/verification/`.

## Stage boundaries

This stage implements PENDING, CANCELLED, and EXPIRED. Payments, SOLD inventory, electronic tickets, refunds, and the HTTP API are not implemented yet.
The next stage adds payment transactions using the same price snapshots, order locks, and idempotency approach.

## Technical references

- [PostgreSQL 17 row locks and consistent locking order](https://www.postgresql.org/docs/17/explicit-locking.html)
- [Psycopg transaction contexts](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第三阶段：订单、锁座、取消与超时释放

本阶段形成可以运行的待支付交易流程；支付、售出、电子票和退款留在下一阶段。
入口为 Docker 中的 Python 命令行，之后 FastAPI 直接调用相同的 BookingService。

## 本轮新增内容

| 文件或目录 | 作用 |
|---|---|
| `migrations/003_booking_orders.sql` | 三张交易表、库存锁座字段和关联约束 |
| `ticketing/booking.py` | 下单、取消、查询、过期清理事务 |
| `ticketing/bootstrap.py` | 迁移登记、受限应用账号与可重复演示数据 |
| `ticketing/__main__.py` | 命令行入口与后台清理循环 |
| `tests/python/test_booking.py` | 独立测试库中的真实数据库集成与并发测试 |
| `Dockerfile`、`requirements.txt` | 固定版本的 Python 运行环境 |

现在有九张业务表，以及记录迁移版本的技术表 `schema_migration`。

## 表之间的关系

```mermaid
erDiagram
    APP_USER ||--o{ BOOKING_ORDER : 创建
    ACTIVITY_SESSION ||--o{ BOOKING_ORDER : 对应
    BOOKING_ORDER ||--|{ BOOKING_ITEM : 包含
    SESSION_SEAT ||--o{ BOOKING_ITEM : 历史预订
    BOOKING_ORDER ||--o{ ORDER_STATUS_HISTORY : 状态变化
    BOOKING_ORDER |o--o{ SESSION_SEAT : 当前锁座
```

### booking_order

| 字段 | 含义 |
|---|---|
| `order_id` | 内部自动编号 |
| `order_no` | 对外展示的唯一订单号 |
| `user_id` | 买家 |
| `session_id` | 此订单对应的唯一场次 |
| `request_id` | 用户级幂等请求 UUID |
| `total_amount` | 明细价格合计，使用 NUMERIC(14,2) |
| `status` | PENDING / CANCELLED / EXPIRED |
| `expires_at` | 支付等待截止时间 |
| `created_at` / `updated_at` | 创建与修改时间 |

`UNIQUE(user_id, request_id)` 将网络重试识别为同一个请求。
同一个请求可以改变座位列表的排列顺序，但不能更换场次或座位集合。
原订单已取消或已过期时，同一 request_id 返回原订单；真正重新购买使用新的 request_id。

### booking_item

一行对应订单中的一个场次座位，主要字段：`item_id`、`order_id`、`session_id`、`session_seat_id`、`unit_price`、`created_at`。
两组组合外键保证订单、明细、库存属于同一个场次。
`unit_price` 是下单价格快照，后续修改库存当前价格不影响原订单。
同一订单不重复包含同一条库存；同一库存可以在取消后出现在另一个新订单的历史明细中。

### order_status_history

记录 `order_id`、`from_status`、`to_status`、`reason`、`actor_user_id` 和 `changed_at`。
创建记录为空状态到 PENDING；终态由 PENDING 到 CANCELLED 或 EXPIRED。
当前状态只进入一次，重复取消或清理不重复添加历史。

### session_seat 的新增字段

- `locked_order_id`：当前占用该库存的订单。
- `locked_until`：占用截止时间，与服务计算的订单截止时间保持一致。
- `status` 开放 AVAILABLE 和 LOCKED。

表内 CHECK 要求 AVAILABLE 的两个锁座字段均为空，LOCKED 的两个字段均非空。
组合外键要求锁座订单与库存属于同一场次，避免跨场次占用。

数据库负责主外键、唯一性、金额范围和锁座字段形态；订单总额与明细合计、完整状态流转、锁座截止时间同步由服务事务实现。
开发交易流程应调用 BookingService，不通过零散 UPDATE 绕过这些步骤。

## 下单事务如何执行

```text
检查用户和开售条件
    ↓
声明幂等请求键、创建待支付订单
    ↓
按库存编号排序，SELECT ... FOR UPDATE
    ↓
验证全部库存存在、属于指定场次、可售且物理座位启用
    ↓
重新读取数据库时钟，计算截止时间与金额
    ↓
写入价格快照明细、锁座信息和初始历史
    ↓
COMMIT；数据库行锁释放，业务 LOCKED 状态保留
```

在 Python 中，`with conn.transaction():` 退出时统一提交；抛出异常时统一回滚。
即便异常发生在明细和锁座更新之后，也不会留下部分订单或部分锁座。
每单 1～50 个不同库存编号；默认锁座 600 秒，且不超过场次开始时间。

## 两种“锁”为什么不同

| 机制 | 作用时间 | 目的 |
|---|---|---|
| PostgreSQL 行锁 | 下单事务执行期间 | 保护检查与修改不被并发请求穿插 |
| 库存 LOCKED 状态 | 提交后到付款等待期结束 | 持续表示座位属于哪个待支付订单 |

用户等待十分钟时不需要维持数据库事务或连接。
所有多座位请求按库存主键排序加锁；取消、释放统一按“订单 → 库存”顺序处理。
连接设置 5 秒锁等待上限和 30 秒语句上限；超时失败会回滚，调用方可以携带原 request_id 重试。

## 取消、清理与重复执行

取消先锁订单并检查买家；待支付且未过期时转为 CANCELLED，已经到期则转为 EXPIRED。
已是终态的订单直接返回当前结果，不再操作库存。
释放只更新 `locked_order_id` 仍属于本订单的行，清空占用字段并写入一条终态历史。

清理任务扫描已经过期的 PENDING 订单，使用 `FOR UPDATE SKIP LOCKED` 跳过其他任务正在处理的订单。
未过期订单不受影响。过期库存由清理任务或该订单的取消操作释放，下单本身不会偷偷重分配其他订单的锁座。
如果发现明细数量和实际占用库存不一致，任务回滚并报错，避免错误释放。

## 部署和迁移

更新 `.env` 时保留原数据库密码；新增 `TICKETING_APP_PASSWORD`（示例见 `.env.example`）。
本次本地安装已生成此配置，无需再复制覆盖 `.env`。

```bash
docker compose up -d --wait --wait-timeout 120 postgres
docker compose run --rm --build db-admin
docker compose run --rm db-admin demo
docker compose run --rm app catalog
```

`db-admin` 使用初始化管理员，只负责迁移和演示数据。
`app` 与 `reservation-worker` 使用 `ticketing_app`，只有查询、交易表插入、订单与库存更新及序列使用权限；没有建表和删除交易记录权限。
本阶段没有登录 API，命令行的 user 参数是本地演示的调用方身份，未来接入 API 时必须从认证上下文取得。

### 迁移版本记录

空库自动执行 001 → 002 → 003，并为每份文件保存 SHA-256。
已有本地库先核对已知 001/002 的字段、触发器和主要约束，登记它们已执行，再应用 003；不重建旧表或移动旧场次。
这是针对当前项目早期手工迁移的兼容路径，不是任意未知数据库的自动修复。
重复 init 跳过相同版本；修改已登记文件会报错，结构变化应新增迁移。
迁移和版本记录在同一个事务中提交，迁移间以数据库咨询锁串行化。

## 演示步骤

先看 `catalog` 中的 user_id、session_id 和 session_seat_id。
新演示使用两个普通用户、单独的已发布活动与未来开售场次，原来 10 月 30/31 日的历史场次保留。
重复 demo 复用仍在未来的演示场次，不重置已有订单、库存状态或票价；没有未来场次时新建未来七天的两场演出。
也可明确指定 `docker compose run --rm db-admin demo --start 2026-12-01T19:00:00+08:00`。

下方数字是占位示例，替换成你在 catalog 中看到的实际编号：

```bash
docker compose run --rm app reserve --user 你的用户编号 --session 你的场次编号 --seats 库存编号A 库存编号B
docker compose run --rm app order --user 你的用户编号 --order 返回的订单编号
docker compose run --rm app cancel --user 你的用户编号 --order 返回的订单编号
```

`--seats` 接收 session_seat_id，不是物理 seat_id。
需要验证请求重试时，首次和后续 reserve 使用同一 `--request-id` UUID。

快速演示超时可用 `reserve ... --hold-seconds 2`，然后运行一次清理或启动后台任务：

```bash
docker compose run --rm app expire
docker compose --profile workers up -d --build reservation-worker
docker compose logs --tail=20 reservation-worker
docker compose stop reservation-worker
```

后台任务每五秒执行一批清理，可同时运行多个清理实例；每批事务失败会回滚，记录错误类型后在下一轮重试。

## 测试与证据

```bash
docker compose run --rm --build tests
```

测试服务使用管理员创建随机命名的 `ticketing_test_*` 临时数据库，迁移后通过受限应用账号调用真实事务逻辑，结束后删除本次测试库。
业务库和既有记录不被清空。测试覆盖：

- 两座订单、价格快照、幂等重试与冲突请求。
- 部分库存不可用、事务末尾故障的完整回滚。
- 两个独立连接争抢座位，以及相同 request_id 的并发重试。
- 取消重试后不释放新订单的库存；其他用户不能读取消订单。
- 超时、未超时、取消与过期任务竞争、释放后重新下单。
- 开售与账户条件、跨场次关联和孤立锁座约束。
- CLI、后台任务单轮、受限数据库权限、迁移重跑、旧结构兼容、样例重跑。

并发测试先让第一个事务持有库存锁，随后启动第二个独立连接。
从 `pg_stat_activity` 和 `pg_blocking_pids()` 观察到第二个连接处于 Lock 等待后才提交第一个事务，避免把顺序请求当作并发实验。
同座位竞争最终一单成功、一单业务失败；相同请求并发最终返回同一个订单。
实测结果与日志见 `docs/verification/`。

## 当前边界

本阶段完成 PENDING、CANCELLED、EXPIRED。尚未实现支付、SOLD、电子票、退款或 HTTP API。
下一阶段增加支付事务，沿用当前价格快照、订单锁与幂等处理方式。

## 技术依据

- [PostgreSQL 17 行锁和一致加锁顺序](https://www.postgresql.org/docs/17/explicit-locking.html)
- [Psycopg 事务上下文](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
