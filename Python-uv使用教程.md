# Python 包管理工具 uv 使用教程

> 实测环境：Windows 11 + uv 0.14.0（2026-12-30）
> 文中带输出示例的命令都在本机跑过；包版本号会随发布变化，以你执行时为准。
> 配套可运行示例在 `uv_examples/` 目录，见文末第 14 节。

## 目录

1. [uv 是什么](#1-uv-是什么)
2. [安装与升级](#2-安装与升级)
3. [三个使用层级](#3-三个使用层级)
4. [项目模式：uv init / add / sync / run](#4-项目模式uv-init--add--sync--run)
5. [单文件脚本模式：PEP 723](#5-单文件脚本模式pep-723)
6. [临时依赖：uv run --with](#6-临时依赖uv-run---with)
7. [工具模式：uvx 与 uv tool](#7-工具模式uvx-与-uv-tool)
8. [Python 版本管理：uv python](#8-python-版本管理uv-python)
9. [兼容老流程：uv venv 与 uv pip](#9-兼容老流程uv-venv-与-uv-pip)
10. [镜像源加速（国内）](#10-镜像源加速国内)
11. [配置文件与环境变量](#11-配置文件与环境变量)
12. [常见坑](#12-常见坑)
13. [命令速查表](#13-命令速查表)
14. [本目录示例文件](#14-本目录示例文件)

---

## 1. uv 是什么

uv 是用 Rust 写的 Python 工具链，一个可执行文件替代了过去五六个工具：

| 你以前用的 | 现在用 uv |
|---|---|
| `pip install` | `uv add`（项目）/ `uv pip install`（传统） |
| `python -m venv .venv` | `uv venv`（`uv run`/`uv sync` 会隐式创建） |
| `pip freeze > requirements.txt` | `uv lock` → `uv.lock` |
| `pip-tools` / `pip-compile` | `uv pip compile` |
| `pipx run` / `pipx install` | `uvx` / `uv tool install` |
| `pyenv install 3.12` | `uv python install 3.12` |
| `poetry add` / `poetry lock` | `uv add` / `uv lock` |

三个关键差异，决定了它快和省心：

- **速度快**：热缓存下解析 + 安装一个包通常在 0.3～1 秒（本机实测 `uv add requests` 全程 1.5 秒，含建虚拟环境和装 6 个包）。
- **全局缓存硬链接**：所有包只在 `%LOCALAPPDATA%\uv\cache` 存一份，各项目 `.venv` 里的文件是硬链接/副本，几十个项目也不重复占盘。
- **锁文件跨平台**：`uv.lock` 一次解析就锁定全平台（Windows/Linux/macOS、不同 CPU）的依赖版本与哈希，不像 `requirements.txt` 一份只能对应一个环境。

> 一句话选型：**新项目直接用 uv；老项目可以只把 `pip install -r requirements.txt` 换成 `uv pip install -r requirements.txt`，其余不动。**

---

## 2. 安装与升级

Windows PowerShell（官方推荐，装到 `%USERPROFILE%\.local\bin`）：

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

其它方式：

```powershell
# winget
winget install --id=astral-sh.uv -e

# 已有 pipx
pipx install uv

# 已有 pip
pip install uv
```

验证与升级：

```bash
uv --version          # uv 0.14.0 (5fa93ac02 2026-12-17 x86_64-pc-windows-msvc)
uv self update        # 升级 uv 自身
```

> 装完要**新开一个终端**，否则 PATH 里找不到 `uv`。本机实际路径：`C:\Users\ZYQ\.local\bin\uv.exe`。

---

## 3. 三个使用层级

uv 有三种用法，按「东西的规模」选，不要混：

| 场景 | 命令 | 产物 |
|---|---|---|
| 临时跑个脚本/一次性命令 | `uv run --with 包 python -c ...` | 无，用完即走 |
| 一个独立 `.py` 脚本要固定依赖 | `uv add --script 脚本.py 包` + `uv run 脚本.py` | `脚本.py` + `脚本.py.lock` |
| 正式项目（多文件、要发布/协作） | `uv init` → `uv add` → `uv run` | `pyproject.toml` + `uv.lock` + `.venv` |
| 装命令行工具（ruff、yt-dlp…） | `uvx 工具名` / `uv tool install 工具名` | `%APPDATA%\uv\tools` |

---

## 4. 项目模式：uv init / add / sync / run

### 4.1 新建项目

```bash
uv init myproj            # 等价于在 myproj 目录里执行 uv init
cd myproj
```

uv 0.14 的 `uv init`（默认 application）在本机生成的骨架：

```
myproj/
├── .git/                 # 自动 git init
├── .gitignore            # 已写好 __pycache__/ .venv 等
├── .python-version       # 内容只有一行：3.12
├── pyproject.toml
├── README.md
└── src/
    └── myproj/
        └── __init__.py   # def main() -> None: print("Hello from myproj!")
```

常用参数：

| 参数 | 作用 |
|---|---|
| `--app` | 应用（默认），带可执行入口，用 `src/` 布局 |
| `--lib` | 库，用于发布包 |
| `--script` | 生成带 PEP 723 头部的单文件脚本（见第 5 节） |
| `--bare` | 只生成 `pyproject.toml`，不建 src、不建 git |
| `--name 名字` | 指定项目名（目录名和包名不同时用） |
| `--python 3.12` | 指定 `.python-version` 内容和 `requires-python` 下界 |
| `--vcs none` | 不执行 `git init`（在已有仓库里建子项目时用） |
| `--build-backend hatch\|setuptools\|poetry…` | 换构建后端，默认 `uv_build` |

### 4.2 生成的 pyproject.toml 逐段说明

```toml
[project]
name = "uvdemo"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
authors = [{ name = "ORBQuan", email = "2669487898@qq.com" }]
requires-python = ">=3.12"
dependencies = [
    "requests>=2.34.2",          # uv add 自动写进来的下界约束
]

[project.scripts]
uvdemo = "uvdemo:main"           # 注册命令：uvdemo -> uvdemo/__init__.py 的 main()

[build-system]
requires = ["uv_build>=0.14.0,<0.15.0"]
build-backend = "uv_build"       # uv 自带的构建后端，不需要再装 hatchling/setuptools

[dependency-groups]
dev = ["pytest>=9.2.0"]          # uv add --dev 写到这里（PEP 735）
```

### 4.3 增删依赖

```bash
uv add requests                 # 加运行依赖 → 写入 dependencies，同时 lock + 安装
uv add "requests>=2.31,<3"      # 带版本约束
uv add "httpx[http2]"           # extras
uv add --dev pytest ruff        # 开发依赖 → [dependency-groups].dev
uv add --group docs mkdocs      # 自定义组 → [dependency-groups].docs
uv add --optional extra pandas  # 可选依赖 → [project.optional-dependencies]
uv remove requests              # 删依赖（会同步 lock 和环境）
uv remove --dev pytest
```

`uv add` 一条命令干三件事：改 `pyproject.toml` → 重新解析并写 `uv.lock` → 同步 `.venv`。本机实测输出：

```
$ uv add requests
Using CPython 3.12.10 interpreter at: c:\Users\ZYQ\AppData\Local\Programs\Python\Python312\python.exe
Creating virtual environment at: .venv
Resolved 6 packages in 317ms
 + certifi==2026.11.20
 + charset-normalizer==3.5.3
 + idna==3.22
 + requests==2.34.2
 + urllib3==2.8.1
 + uvdemo==0.1.0 (from file:///.../uvdemo)
```

### 4.4 锁文件 uv.lock 与 uv sync

| 命令 | 行为 |
|---|---|
| `uv lock` | 只重新解析依赖、更新 `uv.lock`，不动 `.venv` |
| `uv sync` | 按 `pyproject.toml` + `uv.lock` 把 `.venv` 对齐到锁文件（缺的装、多的卸） |
| `uv sync --frozen` | 不检查锁是否过期，直接用现有 `uv.lock` 装（CI / Docker 用，最快） |
| `uv sync --locked` | 断言 `uv.lock` 与 `pyproject.toml` 一致，不一致直接报错退出（CI 用） |
| `uv lock --check` | 只检查锁是否最新，不写文件 |
| `uv lock --upgrade` | 忽略现有锁，全部依赖升到允许的最新版 |
| `uv lock --upgrade-package requests` | 只升 `requests` |
| `uv sync --no-dev` | 不装 dev 依赖组 |
| `uv tree` | 打印依赖树（`--depth 1` 只看一层） |

实测 `uv tree`：

```
uvdemo v0.1.0
└── requests v2.34.2
    ├── certifi v2026.11.20
    ├── charset-normalizer v3.5.3
    ├── idna v3.22
    └── urllib3 v2.8.1
```

关于 `uv.lock` 的三条规矩：

1. **提交到 git**，不要写进 `.gitignore`。
2. **不要手改**；`pyproject.toml` 变了就重跑 `uv lock`。
3. 合并冲突时别逐行手工合：先合好 `pyproject.toml`，然后 `rm uv.lock && uv lock` 重新生成，再提交。

### 4.5 uv run：不用手动激活虚拟环境

```bash
uv run python main.py       # 在项目 .venv 里运行
uv run pytest -q            # 在项目 .venv 里运行已安装的脚本/命令
uv run uvdemo               # 运行 [project.scripts] 注册的入口
uv run python -c "import requests, sys; print(requests.__version__, sys.version.split()[0])"
uv run -m pytest            # 也可以 -m 形式
```

`uv run` 的机制：先确认 `.venv` 与锁文件同步（不同步就自动同步，等价于先跑 `uv sync`），再执行命令。所以日常只需要记 `uv run` 一条，不用 `source .venv/bin/activate`。

几个有用的修饰：

```bash
uv run --no-sync pytest           # 跳过自动同步（环境确定时更快）
uv run --frozen pytest            # 不动 uv.lock
uv run --env-file .env python x.py  # 从 .env 注入环境变量（不用装 python-dotenv）
uv run --no-project --with requests python x.py   # 忽略当前项目，纯临时环境
```

> 注意：`uv run --python 3.14` 这类命令如果和项目 `.python-version` 不同，uv 会**按新版本重建 `.venv`**（本机实测 `.venv` 从 3.12 变成了 3.14.7，输出里打印的解释器路径就是 `.venv\Scripts\python.exe`）。项目里换 Python 版本用 `uv python pin 3.14` 明确改，别随手在 `uv run` 上带。

### 4.6 打包与构建

```bash
uv build            # 生成 dist/xxx-0.1.0.tar.gz 和 dist/xxx-0.1.0-py3-none-any.whl
uv build --wheel    # 只要 wheel
uv publish          # 上传到 PyPI（需要 token，见 uv auth）
```

本机实测 `uv build` 输出：

```
Building source distribution...
Building wheel from source distribution...
Successfully built dist\uvdemo-0.1.0.tar.gz
Successfully built dist\uvdemo-0.1.0-py3-none-any.whl
```

### 4.7 0.14 新增的代码质量命令（目前标 experimental）

```bash
uv format            # 用自带固定版本的 ruff 格式化项目代码
uv format --check    # 只检查不改；--diff 看差异
uv check             # 用 ty 做类型检查
uv audit             # 检查依赖是否有已知漏洞/废弃状态
```

`uv format` 不需要 `uv add ruff`，uv 会下载自己锁定的 ruff 版本（本机是 v0.15.22），团队里格式结果一致。它本质是调用 `ruff format`，额外参数用 `-- <EXTRA_ARGS>` 传给 ruff。

---

## 5. 单文件脚本模式：PEP 723

需求：一个 `.py` 文件，自带依赖声明，别人拿到直接 `uv run 文件.py` 就能跑，不用建项目、不用 pip install。

```bash
uv init --script demo.py --python 3.12     # 生成脚本骨架
```

骨架（PEP 723 规定的 `# /// script` 块，必须在文件顶部）：

```python
# /// script
# requires-python = ">=3.12"
# dependencies = []
# ///


def main() -> None:
    print("Hello from demo.py!")


if __name__ == "__main__":
    main()
```

加依赖有两种方式：

```bash
uv add --script demo.py rich        # 自动改写文件头部并立即解析依赖（不生成锁文件）
# 或者手动编辑文件头
uv lock --script demo.py            # 需要锁文件时再执行，生成 demo.py.lock
```

带依赖的完整示例（`uv_examples/02_rich_table.py` 就是这么写的）：

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["rich>=13.7"]
# ///
from rich.console import Console

Console().print("[bold green]hello uv[/]")
```

运行与锁定：

```bash
uv run demo.py                 # 自动解析依赖、在缓存里建一次性环境并运行
uv lock --script demo.py       # 生成 demo.py.lock，把版本钉死（提交到 git）
uv run --script demo.py        # 显式按脚本模式解析（不依赖是否以 .py 结尾）
```

实测细节：

- 依赖和解释器环境全部放在 `%LOCALAPPDATA%\uv\cache\environments-v2\` 下，按脚本内容哈希命名，**不会**在脚本旁边生成 `.venv`。
- 脚本的 `requires-python = ">=3.12"` 是「下界」，uv 会挑本机可用的**最新**兼容解释器。本机脚本实际跑在 uv 托管的 Python 3.14.7 上（不是系统 3.12）。
- **PEP 723 脚本永远用它自己的环境**：即使把脚本放进项目目录里，`uv run 脚本.py` 用的还是脚本缓存环境，不是项目 `.venv`（本机已验证）。

---

## 6. 临时依赖：uv run --with

不改 `pyproject.toml`、不建项目，借一个包跑一条命令：

```bash
uv run --with rich python -c "from rich import print; print('[bold green]ok[/]')"
uv run --with requests python -c "import requests; print(requests.__version__)"
uv run --with requests --with rich python x.py        # 多个临时依赖
uv run --with-requirements requirements.txt python x.py
uv run --with "httpx==0.28.1" python x.py             # 指定版本
uv run --with jupyter jupyter lab                     # 临时装个大工具跑
```

实测输出（会自动装到缓存里的临时环境，不污染 `.venv`）：

```
$ uv run --with rich python -c "from rich import print; print('[bold green]uv --with 临时依赖 ok[/]')"
Installed 4 packages in 51ms
uv --with 临时依赖 ok
```

> 区别：`--with` 是**叠加层**（项目环境 + 临时包），`--no-project` 是**纯临时环境**（完全忽略项目）。在项目目录里想「干净地试一个新包」用 `uv run --no-project --with 包 python ...`。

---

## 7. 工具模式：uvx 与 uv tool

装全局命令行工具（等价于 pipx，但每个工具一个隔离环境）：

```bash
uvx ruff check .                 # 一次性运行，不安装（= uv tool run ruff check .）
uvx pycowsay "uv"                # 演示：打印一头牛
uvx ruff@0.17.8 --version        # 跑指定版本
uvx --from httpie http GET https://example.com   # 包名和命令名不同时

uv tool install ruff             # 长期安装
uv tool install yt-dlp
uv tool install "ruff==0.17.8"   # 锁定版本安装
uv tool list                     # 列出已安装工具
uv tool upgrade ruff             # 升级某个工具
uv tool upgrade --all            # 升级全部
uv tool uninstall ruff
uv tool dir                      # 工具安装目录
uv tool update-shell             # 把工具目录加进 PATH
```

实测：

```
$ uvx ruff --version
Installed 1 package in 24ms
ruff 0.17.8

$ uv tool install ruff
Installed 1 executable: ruff

$ uv tool list
ruff v0.17.8
- ruff

$ uv tool dir
C:\Users\ZYQ\AppData\Roaming\uv\tools
```

> Windows 上 `uv tool install` 装的可执行文件在 `%USERPROFILE%\.local\bin`。如果提示找不到命令，执行一次 `uv tool update-shell` 并重开终端。
>
> `uvx` 适合「偶尔用一次」；天天用的工具（ruff、yt-dlp、httpie）再 `uv tool install`。

---

## 8. Python 版本管理：uv python

不用再单独装 pyenv：

```bash
uv python list                  # 列出可用 + 本机已装的解释器
uv python install 3.12          # 下载并安装（托管在 %APPDATA%\uv\python）
uv python install 3.12 3.13     # 装多个
uv python install pypy@3.11     # 也可以装 PyPy
uv python find 3.12             # 打印某个版本的解释器路径
uv python pin 3.12              # 写 .python-version（当前目录）
uv python pin 3.12 --global     # 写全局默认
uv python upgrade               # 升级 uv 托管的解释器到最新补丁
uv python uninstall 3.13
```

本机实测：

```
$ uv python find 3.12
c:\Users\ZYQ\AppData\Local\Programs\Python\Python312\python.exe

$ uv python list
cpython-3.16.0a3-windows-x86_64-none        <download available>
cpython-3.14.9-windows-x86_64-none          C:\Users\ZYQ\...\python-3.14.9\python.exe
cpython-3.14.7-windows-x86_64-none          C:\Users\ZYQ\AppData\Roaming\uv\python\cpython-3.14-windows-x86_64-none\python.exe
cpython-3.12.10-windows-x86_64-none         C:\Users\ZYQ\AppData\Local\Programs\Python\Python312\python.exe

$ uv python install 3.13
Downloading cpython-3.13.18-windows-x86_64-none (download) (21.4MiB)
Installed Python 3.13.18 in 3.83s
 + cpython-3.13.18-windows-x86_64-none (python3.13.exe)
```

uv 选解释器的优先级：`.python-version` → 当前激活的 venv → `requires-python` 下界匹配到的、它认识的最新版本（**包括自动下载托管版本**）。所以 `requires-python = ">=3.12"` 时它可能绕过你系统的 3.12 直接用托管的 3.14；想严格钉死就写 `.python-version`（`uv init --python 3.12` 已自动写好）。

---

## 9. 兼容老流程：uv venv 与 uv pip

老项目 / 教程里全是 pip 命令时，不用改工作流，把 `pip` 换成 `uv pip`：

```bash
uv venv                              # 当前目录建 .venv（用默认解释器）
uv venv --python 3.12                # 指定版本
uv venv .venv --seed                 # 额外装 pip/setuptools/wheel（老脚本需要 pip 时）
uv venv --clear                      # 先清空再建

# 下面所有命令都要指定「装到哪个环境」，用 --python 指向目标解释器
uv pip install requests
uv pip install -r requirements.txt
uv pip install -e .
uv pip uninstall requests
uv pip list
uv pip freeze > requirements.txt
uv pip show requests
uv pip check                          # 检查依赖冲突
uv pip tree
```

本机实测（`--seed` 建环境 + 装包）：

```
$ uv venv .venv2 --python 3.12 --seed
Creating virtual environment with seed packages at: .venv2
 + pip==26.3.1
Activate with: .venv2\Scripts\activate

$ uv pip install --python .venv2/Scripts/python.exe pyyaml
Prepared 1 package in 277ms
Installed 1 package in 5ms
 + pyyaml==6.0.5
```

**uv pip 与 pip 最大的不同：没有「当前环境」概念，必须告诉它装哪儿。** 找环境的顺序：

1. `--python <解释器路径>` 或 `--python .venv` 显式指定；
2. 环境变量 `VIRTUAL_ENV`（激活过 venv 就有）；
3. `.venv` 目录自动发现（当前目录或父目录）。

没有激活环境、目录里也没有 `.venv` 时，uv 会直接报错而不是像 pip 那样装到系统 Python——这是保护机制。建议整体写成 `uv pip install --python .venv/Scripts/python.exe ...`，明确无歧义。

老式锁依赖也能干：

```bash
uv pip compile requirements.in -o requirements.txt     # 相当于 pip-compile
uv pip sync requirements.txt                           # 严格按文件对齐环境（多装的会卸掉）
uv export --format requirements-txt --no-hashes --no-emit-project > requirements.txt  # 从 uv.lock 导出
```

实测 `uv pip compile requirements.in -o requirements.txt` 生成的头部：

```
# This file was autogenerated by uv via the following command:
#    uv pip compile requirements.in -o requirements.txt
certifi==2026.11.20
    # via requests
charset-normalizer==3.5.3
    # via requests
...
```

---

## 10. 镜像源加速（国内）

uv 的索引参数在新版本里是 `--default-index`（环境变量 `UV_DEFAULT_INDEX`）。`--index-url` / `UV_INDEX_URL` 是 pip 兼容名，uv 标为 **deprecated**，别在新配置里用。

临时用清华源：

```bash
uv add requests --default-index https://pypi.tuna.tsinghua.edu.cn/simple
UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple uv sync
```

实测（临时切源装 httpx，含网络往返 3.2 秒）：

```
$ UV_DEFAULT_INDEX=https://pypi.tuna.tsinghua.edu.cn/simple uv pip install --python .venv2/Scripts/python.exe -q httpx
$ .venv2/Scripts/python.exe -c "import httpx; print('httpx', httpx.__version__)"
httpx 0.29.0
```

常用镜像：

| 镜像 | 地址 |
|---|---|
| 清华 TUNA | `https://pypi.tuna.tsinghua.edu.cn/simple` |
| 阿里云 | `https://mirrors.aliyun.com/pypi/simple/` |
| 中科大 | `https://pypi.mirrors.ustc.edu.cn/simple/` |
| 腾讯云 | `https://mirrors.cloud.tencent.com/pypi/simple` |

永久配置见下一节（写进 `uv.toml`）。**注意**：本机默认走官方 PyPI 已经很快（解析 317ms），没有特殊需要不必改；换源后某个包缺最新版时记得临时加 `--default-index https://pypi.org/simple` 排查。

---

## 11. 配置文件与环境变量

### 11.1 三层配置

| 位置 | 作用范围 | 说明 |
|---|---|---|
| `pyproject.toml` 的 `[tool.uv]` | 单项目 | 项目级设置，随仓库共享 |
| `uv.toml` 或 `.uv.toml` | 当前目录及子目录 | 不放进 `pyproject.toml` 的独立配置；`uv.toml` 优先于 `pyproject.toml` |
| `%APPDATA%\uv\uv.toml` | 用户全局 | 个人机器级默认（Windows 路径） |

项目里指定索引（`pyproject.toml`）：

```toml
[[tool.uv.index]]
name = "tuna"
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true

[tool.uv]
package = false              # 纯脚本项目、不想被打包时设 false（不生成 wheel）
# dev-dependencies 已废弃，统一用 [dependency-groups]
```

用户全局 `%APPDATA%\uv\uv.toml`：

```toml
[[index]]
url = "https://pypi.tuna.tsinghua.edu.cn/simple"
default = true

# 离线/内网时也可以固定解释器来源
# python-downloads = "never"
```

`uv.toml` 与 `pyproject.toml` 不写 `[tool.uv]` 前缀，直接写键。

### 11.2 常用环境变量

| 变量 | 对应参数 | 用途 |
|---|---|---|
| `UV_DEFAULT_INDEX` | `--default-index` | 默认索引（换源） |
| `UV_INDEX` | `--index` | 额外索引（可多个） |
| `UV_NO_CACHE` | `--no-cache` | 不用缓存 |
| `UV_CACHE_DIR` | `--cache-dir` | 缓存目录 |
| `UV_PYTHON` | `--python` | 默认解释器 |
| `UV_PYTHON_DOWNLOADS=never` | `--no-python-downloads` | 禁止自动下载 Python（内网/断网） |
| `UV_OFFLINE` | `--offline` | 完全离线 |
| `UV_PROJECT_ENVIRONMENT` | — | 改项目 venv 路径/名（如 `.venv312`） |
| `UV_NO_SYNC` | `--no-sync` | `uv run` 不自动同步 |
| `UV_LOCKED` / `UV_FROZEN` | `--locked` / `--frozen` | 锁文件严格模式 |
| `UV_NO_PROGRESS` | `--no-progress` | 关进度条（日志更干净） |

代理（公司网络）：

```bash
export HTTPS_PROXY=http://127.0.0.1:7890
export HTTP_PROXY=http://127.0.0.1:7890
```

### 11.3 缓存管理

```bash
uv cache dir        # C:\Users\ZYQ\AppData\Local\uv\cache
uv cache size       # 当前占用（experimental 命令，本机 1.29GB）
uv cache prune      # 清理失效条目、悬空环境（安全，推荐定期跑）
uv cache clean      # 全清（会删掉脚本模式的环境，下次重装）
```

---

## 12. 常见坑

| 现象 | 原因 | 解决 |
|---|---|---|
| `uv: command not found` | 装完没重开终端，或 `%USERPROFILE%\.local\bin` 不在 PATH | 重开终端；`uv tool update-shell`；检查 PATH |
| PowerShell 里 `.venv\Scripts\Activate.ps1` 报「禁止运行脚本」 | 执行策略 | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`，或干脆不激活，直接用 `uv run` |
| `uv pip install` 报 `No virtual environment found` | uv pip 不像 pip 会装进系统 Python | 加 `--python .venv/Scripts/python.exe`，或先 `uv venv` |
| `uv run` 把项目 Python 换掉了 | 命令行带了 `--python X` 或 `requires-python` 允许更新版本 | 用 `uv python pin 3.12` 写死 `.python-version`，重跑 `uv sync` 复原 `.venv` |
| 换源后某包装不上/版本旧 | 镜像同步延迟 | 临时加 `--default-index https://pypi.org/simple` |
| CI 报 `uv.lock` 不一致 | `pyproject.toml` 改了没重新 lock | 本地跑 `uv lock` 提交；CI 用 `uv sync --frozen`（不校验）或 `--locked`（校验） |
| 磁盘被 uv 占用很大 | 全局缓存 | `uv cache prune`，别急着 `uv cache clean` |
| 内网/无网机器卡在下载 Python | 自动下载托管解释器 | `UV_PYTHON_DOWNLOADS=never`，并预先 `uv python install` 或指定系统 Python |
| `uv init` 在已有 git 仓库里又建了个 `.git` | 默认执行 `git init` | 加 `--vcs none`，或删掉子目录的 `.git` |
| 中文路径/空格路径出错 | 个别构建后端对非 ASCII 路径敏感 | 项目放纯英文路径；uv 自身的 `.venv`/缓存路径本机中文目录没问题，但构建 backend 未必 |
| 脚本模式跑出来的 Python 版本和预期不同 | `requires-python` 只是下界，uv 取最新兼容版本 | 文件头写 `requires-python = "==3.12.*"` 或 `>=3.12,<3.13` |

---

## 13. 命令速查表

| 目的 | 命令 |
|---|---|
| 新建项目 | `uv init myproj` |
| 加/删依赖 | `uv add requests` / `uv remove requests` |
| 加开发依赖 | `uv add --dev pytest` |
| 安装/同步环境 | `uv sync` |
| 运行 | `uv run python main.py` / `uv run pytest` |
| 只更新锁 | `uv lock` / `uv lock --upgrade` |
| 锁检查 | `uv lock --check` / `uv sync --locked` |
| 依赖树 | `uv tree` |
| 打包 | `uv build` |
| 格式化/类型检查/审计 | `uv format` / `uv check` / `uv audit` |
| 单文件脚本 | `uv init --script x.py` → `uv add --script x.py rich` → `uv run x.py` |
| 临时依赖 | `uv run --with rich python x.py` |
| 跑工具 | `uvx ruff check .` / `uv tool install ruff` |
| 管理 Python | `uv python list` / `install 3.12` / `pin 3.12` |
| 传统 venv | `uv venv --seed` |
| 传统 pip | `uv pip install -r requirements.txt --python .venv/Scripts/python.exe` |
| 兼容导出 | `uv export --format requirements-txt --no-hashes --no-emit-project` |
| 缓存 | `uv cache dir` / `prune` / `clean` |
| 自升级 | `uv self update` |

---

## 14. 本目录示例文件

```
uv_examples/
├── README.md                  # 示例运行说明
├── 01_hello.py                # 最简 PEP 723 脚本（无第三方依赖）
├── 02_rich_table.py           # 带 rich 依赖的单文件脚本：打印命令速查表
├── 03_cli_typer.py            # 单文件 CLI 脚本（typer 解析参数）
└── greet_project/             # 完整项目示例：src 布局 + 打包 + 入口 + pytest
    ├── .gitignore
    ├── .python-version
    ├── pyproject.toml
    ├── uv.lock
    ├── README.md
    ├── src/greet_demo/__init__.py
    └── tests/test_greet.py
```

在本目录执行：

```bash
cd uv_examples

uv run 01_hello.py 张三
uv run 02_rich_table.py
uv run 03_cli_typer.py 张三 --times 2 --upper

cd greet_project
uv sync                # 按 uv.lock 还原环境（首次自动建 .venv）
uv run greet-demo      # 你好，世界！
uv run greet-demo uv --upper
uv run pytest -q       # 2 passed
```

实测输出：

```
$ uv run 01_hello.py 张三
你好，张三！
当前解释器：C:\Users\ZYQ\AppData\Local\uv\cache\environments-v2\01-hello-16f9b5017c6b894c\Scripts\python.exe
Python 版本：3.14.7

$ uv run 03_cli_typer.py 张三 --times 2 --upper
Installed 13 packages in 162ms
HELLO, 张三!
HELLO, 张三!

$ uv run greet-demo uv --upper
你好，UV！

$ uv run pytest -q
..                                                                       [100%]
2 passed in 0.05s
```

> `greet_project` 里没有提交 `.venv`（已由 `.gitignore` 忽略），换机器后 `uv sync` 一条命令就能还原到完全一致的依赖版本。

---

## 参考

- 官方文档：<https://docs.astral.sh/uv/>
- 项目配置：<https://docs.astral.sh/uv/concepts/projects/>
- 脚本依赖（PEP 723）：<https://docs.astral.sh/uv/guides/scripts/>
- 工具：<https://docs.astral.sh/uv/guides/tools/>
- 索引与镜像配置：<https://docs.astral.sh/uv/concepts/indexes/>
