[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Stage 7: Automated Tests and Fresh Deployment Verification

The transaction system, FastAPI API, lightweight frontend, and three-language switching are merged into `main`. This stage provides automatic checks for future changes and a reproducible deployment-verification entry point.

## How GitHub Actions works

The workflow is `.github/workflows/ci.yml`. Pushes to `main` or `codex/**` and pull requests targeting `main` trigger CI. It can also be started manually from Actions.

| Check | Coverage |
|---|---|
| Frontend checks | JavaScript syntax, amount precision, request IDs, text escaping, translation entries, language preferences, and other frontend tests |
| PostgreSQL and fresh deployment | Image build, fresh PostgreSQL, repeatable migrations/demo data, Python integration tests, SQL constraints, real HTTP transactions, and background expiration cleanup |

The two jobs run separately on GitHub-hosted Ubuntu 24.04. Tests generate temporary random passwords, so no database password needs to be configured in GitHub and no connection to the local development database is needed.
The workflow grants repository read access only and pins third-party Actions to specific commits. It verifies code without deploying a server or automatically releasing the application.

Open the run in Actions; both jobs must be green for CI to pass. The PR Checks page shows the same results.
On failure, expand the red step. Deployment logs and results are in the run's `deployment-*` artifact, retained for seven days. Cancellation or timeout may interrupt artifact upload.
Branch protection requiring successful checks before merging is not enabled at this stage, so check the results explicitly before merging.

## Reproducing a fresh deployment locally

You need running Docker, Compose v2, and Python 3.10 or later. The script uses only the Python standard library and does not require Conda activation; normal application deployment still needs only Docker.

From the repository root:

```bash
python3 scripts/verify_deployment.py
```

On Windows without a `python3` command, use `python scripts/verify_deployment.py`. Reports default to `artifacts/deployment/`, which is excluded from Git and the image.
Use `--report-dir` to choose another directory.

The script copies the current source needed by Dockerfile, excluding personal `.env`, the original database, and `.git`. It creates a randomly named Compose project, separate image tags, fresh volumes, and random local ports, then:

1. Builds the image, starts fresh PostgreSQL, applies migrations, and repeats initialization to check repeatability.
2. Generates future demo sessions twice and confirms the same session IDs are reused.
3. Runs real PostgreSQL Python integration tests and early SQL constraint scripts, checks test-database cleanup, and verifies the application role has neither superuser nor database-creation privileges.
4. Starts the API and background worker, then checks the home page, language asset, readiness probe, and OpenAPI through host HTTP.
5. Registers two temporary users and exercises failed/successful payment, idempotent retry, refund, resale, old-refund retry, and a final refund, confirming inventory becomes available again.
6. Creates an order with a one-second hold and waits for the actual worker to expire it and release its seat.
7. Saves logs, removes this temporary project's containers, network, and volumes, removes its image tags, and verifies no containers or volumes remain.

On normal completion or a catchable exception, the script cleans up its own resources without touching the regular `ticketing-warehouse` project. Forced process termination or an unavailable Docker daemon can prevent cleanup. Use the report's `project` value to identify those resources after restoring Docker.
Build caches and downloaded base images remain for later runs. A fresh deployment means new configuration and empty data volumes, not clearing the entire host Docker cache each time.

## Reading the results

- `summary.json`: overall status, platform, migration/demo checks, HTTP transactions, worker, and cleanup results.
- `python-tests.txt`: full Python test output, including concurrency lock-wait evidence.
- `sql-*.txt`: early database constraint checks.
- `http-demo.json`: temporary-environment order, payment, refund, and inventory receipts, without passwords or tokens.
- `service-logs.txt` and `cleanup.txt`: service logs and temporary-resource cleanup records.

Actual browser interaction and layout evidence remains in the stage-six and language-switching records. Node tests do not replace browser testing.

## Daily development workflow

Create a feature branch from the latest `main`, make changes, check locally, commit and push, inspect CI, and then create a PR. Merge after checks pass and the change scope is reviewed, then synchronize local `main` with the remote.
Schema changes still require new migrations rather than modifying registered files. Warehouse features are developed later on a separate branch.

---

<a id="chinese"></a>

[English](#english) | 简体中文

# 第七阶段：自动化测试与全新部署验收

交易系统、FastAPI、轻量前端和三语切换已合入 `main`。本阶段让后续改动可以自动验证，并提供可复现的部署验收入口。

## GitHub Actions 怎么工作

工作流位于 `.github/workflows/ci.yml`。推送到 `main` 或 `codex/**`、向 `main` 提交 PR，都会触发 CI；也可在 Actions 页手动运行。

| 检查 | 验证内容 |
|---|---|
| Frontend checks | JavaScript 语法、金额精度、请求编号、文本转义与三语词条、语言偏好等前端测试 |
| PostgreSQL and fresh deployment | 构建应用镜像、全新 PostgreSQL、迁移与样例重复执行、Python 集成测试、SQL 约束、真实 HTTP 交易、后台过期清理 |

两个任务在 GitHub 提供的 Ubuntu 24.04 环境分别运行。测试使用随机生成的一次性密码，不需要在 GitHub 配置数据库密码或连接本机数据库。
工作流只授予仓库读取权限，第三方 Actions 固定到具体提交。它验证代码，不发布服务器或自动上线。

在仓库 Actions 页打开运行记录，两个任务均为绿色才表示本次 CI 通过。PR 的 Checks 页会显示同样的结果。
失败时展开红色步骤查看原因；部署验收的日志和结果位于该次运行的 `deployment-*` artifact 中，保留七天。取消或超时可能中断日志上传。
当前没有启用“必须通过检查才允许合并”的分支保护，合并前仍需主动确认检查结果。

## 在自己电脑重现全新部署

需要运行中的 Docker、Compose v2 和 Python 3.10+。脚本仅使用 Python 标准库，不要求激活 Conda；正常部署本身仍只需要 Docker。

在仓库根目录运行：

```bash
python3 scripts/verify_deployment.py
```

Windows 如果没有 `python3` 命令，使用 `python scripts/verify_deployment.py`。结果默认写入 `artifacts/deployment/`，此目录不提交 Git，也不会进入镜像。
可以用 `--report-dir` 指定单独的报告目录。

脚本会复制 Dockerfile 需要的当前源码，不复制个人 `.env`、原数据库或 `.git`。随后创建随机名称的 Compose 项目、独立镜像标签、新数据卷及随机本机端口，并执行：

1. 构建镜像并启动全新 PostgreSQL，应用迁移，再次运行初始化以检查可重复性。
2. 两次生成未来演示场次，确认复用相同场次编号。
3. 运行真实 PostgreSQL Python 集成测试和早期 SQL 约束脚本，检查临时测试库已删除、应用角色无超级用户或建库权限。
4. 启动 API 与后台清理进程，通过宿主机 HTTP 检查首页、语言资源、就绪探针和 OpenAPI。
5. 注册两个临时用户，执行模拟失败支付、成功支付、幂等重试、退款、重售、旧退款重试及再次退款；确认库存恢复可售。
6. 创建一秒后过期的订单，等待实际 worker 将其关闭并释放座位。
7. 保存日志，删除本次临时项目的容器、网络和数据卷，移除本次镜像标签；确认没有遗留容器和数据卷。

脚本会在正常结束和可捕获异常时清理本次资源，不操作日常 `ticketing-warehouse` 项目。系统强制终止进程或 Docker 守护进程不可用时无法保证清理，报告中的 `project` 可用于识别本次资源，恢复 Docker 后再处理。
Docker 构建缓存和拉取的基础镜像保留，便于下次运行。全新部署指新配置与空数据卷，不表示每次清空本机 Docker 缓存。

## 如何看验收结果

- `summary.json`：总体状态、平台、迁移与样例验证、HTTP 交易、worker 和清理结果。
- `python-tests.txt`：完整 Python 测试记录，包含并发锁等待证据。
- `sql-*.txt`：早期数据库约束验证结果。
- `http-demo.json`：临时环境的订单、支付、退款与库存回执，不包含密码和令牌。
- `service-logs.txt` 和 `cleanup.txt`：服务日志与临时资源清理记录。

前端实际浏览器交互与布局证据仍见第六阶段及三语切换验证文档；Node 测试不替代浏览器测试。

## 日常开发顺序

从最新 `main` 创建功能分支，修改并在本地检查，提交推送后查看 CI，再创建 PR。通过检查、确认变更范围后合并，最后将本地 `main` 同步到远端。
数据库结构变化继续新增迁移，不改动已经登记的旧迁移。数仓功能在后续独立分支中开发。
