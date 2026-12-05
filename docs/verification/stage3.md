[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 3 Verification Record

Verification date: 2026-11-02. Platform: macOS / Apple Silicon, Docker Compose, PostgreSQL 17.11, Python 3.12.16, and Psycopg 3.2.13.

- All 19 Python database integration tests and 14 existing SQL scenarios passed.
- Two independent database connections actually overlapped. Lock / transactionid waits and blocker IDs were observed; see the logs for details.
- Only one order succeeded in same-seat contention; concurrent identical request_id values returned the same order.
- All temporary test databases were removed. Business-database record counts were unchanged before and after testing.
- Dates for historical sessions 5 and 6 were preserved; no historical session was moved.
- Actual business-database demo: order 1 held two seats and was cancelled; order 2 was automatically changed to EXPIRED by the worker running every five seconds.
- Inventory returned to AVAILABLE after the demo, while orders and status history remained.
- reservation-worker was left running; stop it with `docker compose stop reservation-worker`.
- No Git commit or push was made during this verification round.

Log: [stage3-tests.txt](stage3-tests.txt). Actual order, history, and inventory snapshots: [stage3-demo.json](stage3-demo.json).

Reproduce the tests with `docker compose run --rm --build tests`.

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第三阶段验证记录

验证日期：2026-11-02。平台：macOS / Apple Silicon，Docker Compose，PostgreSQL 17.11，Python 3.12.16，Psycopg 3.2.13。

- 19 项 Python 数据库集成测试通过，另有 14 项既有 SQL 场景通过。
- 两个独立数据库连接真实重叠，观察到 Lock / transactionid 等待及阻塞者编号，详细证据见日志。
- 同座位竞争仅一个订单成功；相同 request_id 并发返回同一订单。
- 测试创建的临时数据库已全部删除；测试前后业务库记录数一致。
- 原有场次 5、6 的日期保留，没有移动历史场次。
- 业务库实际演示：订单 1 锁住两个座位后取消；订单 2 由五秒周期后台任务自动变为 EXPIRED。
- 演示结束后座位恢复 AVAILABLE，订单及状态历史保留。
- reservation-worker 保持运行；可用 docker compose stop reservation-worker 停止。
- 本轮未提交或推送 Git。

日志：[stage3-tests.txt](stage3-tests.txt)。实际订单、历史和库存快照：[stage3-demo.json](stage3-demo.json)。

复现测试：`docker compose run --rm --build tests`。
