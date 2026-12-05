[English](#english) | [简体中文](#chinese)

<a id="english"></a>

# Local Development with Anaconda

Environment name: `ticketing-warehouse`. Local installation: `/opt/anaconda3/envs/ticketing-warehouse`.
Python 3.12.16 matches the Docker Python version; project dependencies come from requirements.txt.
Conda manages the host Python environment, while Docker continues providing PostgreSQL and reproducible runtime deployments.

## Activation and checks

Open a new VS Code terminal and enter the repository root:

```bash
conda activate ticketing-warehouse
python --version
which python
python -m pip check
python -m ticketing --help
```

After activation, the prompt usually shows `(ticketing-warehouse)`.
The local interpreter should be `/opt/anaconda3/envs/ticketing-warehouse/bin/python`.
Leave the environment with `conda deactivate`.

## VS Code

This interpreter has already been selected through the Python environment picker on the local machine.
On another machine, press Cmd+Shift+P, or Ctrl+Shift+P on Windows/Linux, and run Python: Select Interpreter.
Choose ticketing-warehouse or enter the Python path for that environment on the current machine.
Open a new terminal after selecting the interpreter so activation takes effect; existing terminals can run `conda activate` manually.

## Reproducing the environment on another machine

Install Anaconda or Miniconda first, then run from the repository root:

```bash
conda env create --file environment.yml
conda activate ticketing-warehouse
```

An existing environment does not need to be recreated. After dependency files change, run:

```bash
python -m pip install -r requirements.txt
```

environment.yml contains neither an absolute local installation prefix nor database passwords and can be committed to GitHub.
Installation and runtime have been verified on macOS ARM64; other platforms need their own validation.

## Database connection differences

Default project connection settings target Docker's container network. To run database commands directly from host Conda, set:

| Environment variable | Host development value |
|---|---|
| PGHOST | 127.0.0.1 |
| PGPORT | POSTGRES_PORT from .env; defaults to 15432 |
| PGDATABASE | POSTGRES_DB from .env; defaults to ticketing |
| PGUSER | ticketing_app |
| PGPASSWORD | TICKETING_APP_PASSWORD from .env |

Set these variables in the host terminal before running `python -m ticketing catalog`.
Keep database passwords in the local .env or current process environment, never in environment.yml.
An actual query from Conda to the Docker database has been verified using the restricted application account.

For Docker commands, Compose supplies connection settings automatically:

```bash
docker compose run --rm app catalog
docker compose run --rm tests
```

Running integration tests in tests/python directly on the host also requires separate test-administrator credentials. Prefer the tests service above for routine checks; its isolated test-database workflow is already configured.

---

<a id="chinese"></a>

[English](#english) | 简体中文

# Anaconda 本地开发环境

环境名称：`ticketing-warehouse`。本机位置：`/opt/anaconda3/envs/ticketing-warehouse`。
Python 3.12.16，与 Docker 的 Python 版本一致；项目依赖从 requirements.txt 安装。
Conda 管理本机 Python 环境，Docker 继续提供 PostgreSQL 和可复现的运行部署。

## 激活与验证

在 VS Code 新建终端，进入项目根目录：

```bash
conda activate ticketing-warehouse
python --version
which python
python -m pip check
python -m ticketing --help
```

激活成功后终端通常显示 `(ticketing-warehouse)`。
本机解释器应为 `/opt/anaconda3/envs/ticketing-warehouse/bin/python`。
退出环境使用 `conda deactivate`。

## VS Code

本机已通过 Python 环境选择器选中此解释器。
在新电脑上使用 Cmd+Shift+P（Windows/Linux 为 Ctrl+Shift+P），运行 Python: Select Interpreter。
选择 ticketing-warehouse，或手动输入当前机器上该环境的 Python 路径。
选择解释器后，新建终端使环境激活生效；已有终端可手动执行 conda activate。

## 在其他电脑复现

先安装 Anaconda 或 Miniconda，在项目根目录执行：

```bash
conda env create --file environment.yml
conda activate ticketing-warehouse
```

环境已存在时不必重新创建；依赖文件变化后执行：

```bash
python -m pip install -r requirements.txt
```

environment.yml 不包含本机绝对安装前缀或数据库密码，可提交 GitHub。
当前在 macOS ARM64 完成安装与运行验证，其他平台需要各自验证。

## 数据库连接的区别

项目当前默认连接参数面向 Docker 容器网络。本机 Conda 直接运行数据库命令时需要设置：

| 环境变量 | 本机开发值 |
|---|---|
| PGHOST | 127.0.0.1 |
| PGPORT | .env 中 POSTGRES_PORT，默认 15432 |
| PGDATABASE | .env 中 POSTGRES_DB，默认 ticketing |
| PGUSER | ticketing_app |
| PGPASSWORD | .env 中 TICKETING_APP_PASSWORD |

这些变量可在本机终端设置后再运行 `python -m ticketing catalog`。
数据库密码保留在本地 .env 或当前进程环境中，不写进 environment.yml。
本次已使用受限应用账号完成从 Conda 到 Docker 数据库的实际查询验证。

继续沿用 Docker 命令时，连接参数由 Compose 自动提供：

```bash
docker compose run --rm app catalog
docker compose run --rm tests
```

本机直接执行 tests/python 中的集成测试还需单独配置测试管理员凭据；日常验证优先使用上述 tests 服务，其测试库隔离流程已配置好。
