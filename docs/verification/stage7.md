[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 7: Automated Testing and Deployment Verification

Verification date: 2026-11-04. The API, frontend, and three-language switching had been merged into main through PR #3 (eb907d9).

## Fresh local environment

macOS 15.7.9 / Apple Silicon ARM64, Docker Compose v2.32.4-desktop.1.
`python3 scripts/verify_deployment.py --report-dir /private/tmp/ticketing-stage7-local` passed in approximately one minute.

- Used random passwords, random local ports, separate image tags, and fresh data volumes without reading the original development .env.
- Registered five migrations and passed repeated initialization. Repeated demo generation reused the same session IDs.
- All 57 real PostgreSQL Python integration tests passed, including authentication/authorization, orders, lock contention, payments/refunds, and upgrade compatibility.
- Both early SQL files passed all 14 constraint checks and rolled back their sample data.
- Host HTTP checks passed for the home page, language asset, readiness, and OpenAPI. Failed/successful payment, refund, resale, old-refund retry, and final inventory release passed.
- The actual worker changed a one-second-hold order to EXPIRED and restored inventory to AVAILABLE.
- Test-database cleanup and restricted-role checks passed. Temporary Compose containers and volumes were removed, along with image tags.
- The original ticketing-warehouse PostgreSQL, API, and worker kept running without being recreated or cleared.
- Node.js v22.14.0: syntax checks and all 15 frontend/language tests passed.

Local records: [result summary](stage7-local-summary.json) and [Python tests](stage7-local-tests.txt).

## GitHub Linux environment

Both push and PR checks for commit `e4270dc` passed. PR #4 showed 4 / 4 checks OK.
The GitHub Ubuntu 24.04 / AMD64 deployment job took 1 minute 38 seconds. Its actual kernel platform was `Linux-7.0.0-1017-azure-x86_64-with-glibc2.39`.
The result was passed: five migrations, repeatable demo data, HTTP payment/refund/resale, background expiration, and temporary-resource cleanup all succeeded. All 26 report files were uploaded.

- [First complete CI run](https://github.com/xiaoyeZh/ticketing-warehouse/actions/runs/41792520164)
- [PR checks](https://github.com/xiaoyeZh/ticketing-warehouse/pull/4/checks)

Report artifacts are retained for seven days. Run status and logs remain available in Actions.

This automation did not add browser-interaction tests. Existing stage6 and web-i18n records provide the actual browser evidence.

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第七阶段：自动化测试与部署验收

验证日期：2026-11-04。API、前端与三语切换已通过 PR #3 合入 main（eb907d9）。

## 本机全新环境

macOS 15.7.9 / Apple Silicon ARM64，Docker Compose v2.32.4-desktop.1。
执行 `python3 scripts/verify_deployment.py --report-dir /private/tmp/ticketing-stage7-local`，约一分钟通过。

- 使用随机密码、随机本机端口、独立镜像标签和全新数据卷，不读取原开发库 .env。
- 五次迁移登记，重复初始化通过；演示场次重复生成复用原编号。
- 57 项真实 PostgreSQL Python 集成测试通过，含登录权限、订单、锁竞争、支付退款及升级兼容。
- 两个早期 SQL 文件共 14 项约束检查通过，末尾回滚。
- 宿主机 HTTP 检查首页、语言资源、就绪状态及 OpenAPI 成功；模拟失败支付、成功支付、退款、重售、旧退款重试及最终库存回收成功。
- 一秒占用订单由实际后台 worker 改为 EXPIRED，库存恢复 AVAILABLE。
- 测试库清理及受限应用角色检查通过；临时 Compose 容器和数据卷清理通过，镜像标签已移除。
- 原 ticketing-warehouse 的 PostgreSQL、API 与 worker 继续运行，未重建或清空。
- Node.js v22.14.0：语法检查通过，15 项前端与三语测试全部通过。

本机记录：[结果摘要](stage7-local-summary.json)、[Python 测试](stage7-local-tests.txt)。
## GitHub Linux 环境

提交 `e4270dc` 的 push 与 PR 两组检查均通过，PR #4 显示 4 / 4 checks OK。
GitHub Ubuntu 24.04 / AMD64 的部署任务耗时 1 分 38 秒，实际内核平台为 `Linux-7.0.0-1017-azure-x86_64-with-glibc2.39`。
结果为 passed，迁移数 5、样例可重复、HTTP 支付退款重售、后台过期及临时资源清理全部通过；26 个报告文件成功上传。

- [首次完整 CI](https://github.com/xiaoyeZh/ticketing-warehouse/actions/runs/41792520164)
- [PR 检查](https://github.com/xiaoyeZh/ticketing-warehouse/pull/4/checks)

报告 artifact 保留七天；运行状态和日志可继续在 Actions 页查看。

本次自动化不覆盖新的浏览器交互测试，实际网页交互证据沿用 stage6 与 web-i18n 记录。
