# 01 · Python 基础与开发工具

[返回学习索引](../Learning_Log.md)

## PY-001 安装与虚拟环境

项目依赖的 Python 或第三方包版本可能互不兼容。为每个项目创建独立的虚拟环境（virtual environment），可以避免给一个项目升级依赖时影响另一个项目。

### Conda 命令速查

以下命令在 PowerShell 中执行。`-n` 指定环境名（name），`-f` 指定文件（file）。示例使用练习环境 `test_env`。

| 想做什么 | 命令 |
| --- | --- |
| 列出环境，查看当前激活的 `*` 标记 | `conda env list` |
| 创建环境并指定 Python 版本 | `conda create -n test_env python=3.11` |
| 激活环境 | `conda activate test_env` |
| 查看当前 Python 版本 | `python --version` |
| 安装 NumPy | `conda install numpy` |
| 列出当前环境的包 | `conda list` |
| 导出当前环境 | `conda env export -f environment.yml` |
| 退出当前环境 | `conda deactivate` |
| 从文件重建环境，另取一个名字 | `conda env create -n test_env_copy -f environment.yml` |

`python=3.11` 是一个参数，等号两侧不要加空格。直接指定包和版本时用 `conda create`，读取环境文件时用 `conda env create`。

### 解释器与模块搜索路径

| 要确认什么 | 搜索机制 | 如何验证 |
| --- | --- | --- |
| 输入 `python` 后运行哪个解释器（interpreter） | 激活 Conda 环境会调整当前终端的 `PATH`，让该环境的可执行文件排在前面 | 在 PowerShell 用 `where.exe python` 查看候选路径，在 Python 用 `sys.executable` 确认实际路径 |
| 执行 `import numpy` 时从哪里加载包 | 解释器启动时初始化 `sys.path`，通常包含本环境的第三方包目录 `Lib\site-packages` | 在 Python 用 `sys.path` 查看搜索目录，用 `np.__file__` 确认实际来源 |

激活 `ai4s` 后，`where.exe python` 仍能列出 `base` 的解释器，但这并不意味着 `ai4s` 可以导入只装在 `base` 中的包。PowerShell 中的 `where` 是 `Where-Object` 的别名，查找程序要写完整的 `where.exe`。

在 PowerShell 输入 `python` 进入交互模式（REPL），看到 `>>>` 后执行以下代码。最后三行需要当前环境已安装 NumPy。

```python
import sys
print(sys.executable)
print(*sys.path, sep="\n")

import numpy as np
print(np.__version__)
print(np.__file__)
```

用 `exit()` 返回 PowerShell，再执行 Conda 命令。

交互模式下，`sys.path` 中的空字符串 `''` 代表当前工作目录。直接运行 `python train.py` 时，通常先搜索脚本所在目录。如果同目录的 `numpy.py` 被优先导入，就发生了**模块遮蔽（module shadowing）**。遇到 `np.array` 等属性缺失时，先检查 `np.__file__`。

### 环境记录与科研复现

同平台重建环境时，默认导出会保留具体版本及间接依赖。跨平台迁移时，可用 `conda env export --from-history -f environment.yml` 只导出历史中显式指定的 Conda 依赖，另行记录用 pip 安装的包。重建环境有助于复现研究结果，还需留意数据版本、随机种子和硬件差异。

## PY-002 包管理与依赖记录

### pip 命令速查

pip 主要安装 Python 包，默认从 Python 包索引（PyPI）获取。Conda 同时管理环境和软件包，可从软件频道（channel）安装 Python 解释器、Python 包和其他软件。混用时，先用 Conda 安装所需依赖，再用 pip 补充缺少的包。

激活目标环境后，用 `python -m pip` 让[当前解释器](#解释器与模块搜索路径)运行 pip，避免终端找到其他环境的 `pip.exe`。

| 想做什么 | PowerShell 命令 |
| --- | --- |
| 确认 pip 路径和 Python 版本 | `python -m pip --version` |
| 列出包和版本 | `python -m pip list` |
| 查看安装目录、依赖及被依赖情况 | `python -m pip show pandas` |
| 安装指定版本 | `python -m pip install "numpy==1.26.4"` |
| 在指定范围内安装 | `python -m pip install "scipy>=1.10,<1.15"` |
| 升级包 | `python -m pip install --upgrade numpy` |
| 卸载包 | `python -m pip uninstall numpy` |
| 检查已声明的依赖是否缺失或版本冲突 | `python -m pip check` |

`pip check` 通过后，还要实际运行项目，验证包能否导入、代码能否正常执行。

### 依赖关系与版本约束

如果项目只直接使用 pandas，pandas 就是**直接依赖（direct dependency）**。它依赖的 NumPy 对这个项目而言是**间接依赖（transitive dependency）**。安装 pandas 时，pip 默认会解析依赖并安装缺少的包。

| 查看哪个包 | 看哪个字段 | 如何理解 |
| --- | --- | --- |
| pandas | `Requires` 中有 `numpy` | pandas 需要 NumPy |
| NumPy | `Required-by` 中有 `pandas` | pandas 是使用 NumPy 的包之一 |

Conda 常用 `numpy=1.26.4` 指定版本。pip、`requirements.txt` 和 `pyproject.toml` 的依赖列表用 `numpy==1.26.4`。PowerShell 中用引号包住含 `<` 或 `>` 的安装参数。

| pip 版本约束 | 允许的版本（以普通正式版为例） |
| --- | --- |
| `numpy==2.5.4` | 只允许 2.5.4 |
| `numpy!=2.5.4` | 排除 2.5.4 |
| `numpy>=2.0,<3.0` | 两个条件同时满足，含 2.0，不含 3.0 |
| `numpy~=2.4.0` | `>=2.4.0,<2.5.0`，不接受 2.5.4 |
| `numpy~=2.4` | `>=2.4,<3.0`，接受 2.5.4 |

### 三种依赖文件

| 目标 | 文件及内容 | 如何使用 |
| --- | --- | --- |
| 安装一组 Python 包 | `requirements.txt` 每行写一项，如 `pandas>=2.0` | `python -m pip install -r requirements.txt` |
| 创建包含指定 Python 版本的环境 | `environment.yml` 记录环境名、频道和依赖 | `conda env create -f environment.yml` |
| 让别人安装和使用自己的项目 | `pyproject.toml` 声明项目元数据、依赖和构建配置 | 在已配置好打包的项目根目录运行 `python -m pip install .` |

**手写依赖还是自动导出？** 手写时通常列出项目的直接依赖。运行 `python -m pip freeze` 会列出当前环境中已安装的包，可能包含间接依赖和无关包。它不会扫描项目代码，也不记录 Python 解释器和系统库。用 `python -m pip freeze > requirements.txt` 保存前，先确认不会覆盖手写的文件。

**练习一 · 环境文件**　`environment.yml` 中的 `- pip` 安装 pip 工具，`- pip:` 下缩进的条目交给 pip 安装。

```yaml
name: materials_ml
channels:
  - conda-forge
dependencies:
  - python=3.11
  - numpy=1.26.4
  - pandas
  - scikit-learn
  - pip
  - pip:
      - pymatgen
```

创建命令中的 `env` 是固定子命令。Conda 从文件的 `name` 读取环境名，创建后用 `conda activate materials_ml` 激活。

**练习二 · 项目配置**　`pyproject.toml` 中的 `requires-python` 声明兼容范围，不负责安装解释器。以下是另一个项目的 `[project]` 片段。

```toml
[project]
name = "protein-prediction"
version = "0.1.0"
description = "Protein structure prediction"
requires-python = ">=3.10,<3.13"
dependencies = [
    "numpy==1.26.4",
    "pandas>=2.0",
    "torch>=2.0,<3.0",
]
```

**科研复现**　按项目选择并维护依赖文件，无需凑齐三份。在干净的环境中按 README 的步骤重建并试跑。记录代码版本、数据划分、随机种子、超参数和关键软硬件版本，让别人能核对实验结果。

## PowerShell 文件操作

![PowerShell 命令速查，按查看、切换目录、新建、复制与移动分组](assets/images/powershell-commands.svg)

<details>
<summary>展开查看可复制的命令</summary>

| 想做什么 | 命令 |
| --- | --- |
| 查看当前位置 | `pwd` |
| 列出当前目录的文件和文件夹 | `ls` |
| 查看文件内容 | `cat a.txt` |
| 进入项目根目录 | `cd E:\AI4sic_1` |
| 进入子目录 | `cd notes` |
| 返回上一级目录 | `cd ..` |
| 回到用户主目录 | `cd ~` |
| 新建文件 | `ni notes.md` |
| 新建文件夹 | `mkdir notes` |
| 在已有目录里新建文件 | `ni notes/b.txt` |
| 复制到已有目录 | `cp a.txt notes/` |
| 移动到已有目录 | `mv a.txt notes/` |
| 把文件移到上一级目录 | `mv notes.md ..` |
| 给文件改名 | `mv notes.md summary.md` |

`.` 表示当前目录，`..` 表示上一级目录。新建或移动文件前，先用 `pwd` 确认位置。

</details>

## Git 日常提交

![Git 提交流程，从工作区用 git add 暂存，用 git commit 提交到本地仓库，再用 git push 推送到 GitHub](assets/images/git-workflow.svg)

<details>
<summary>展开查看可复制的命令</summary>

在项目根目录执行，按实际改动选择要暂存的文件。

```powershell
git status                                        # 查看文件状态
git add Learning_Log.md 01_python_basics/Notes.md  # 暂存索引和第一章笔记
git add 01_python_basics/assets/images/            # 有新配图时一起暂存
git diff --cached --stat                          # 核对暂存的文件和改动量
git commit -m "更新学习笔记"                      # 保存本地版本
git push                                          # 推送到 GitHub
```

- 要暂存当前目录及子目录的全部改动，用 `git add .`。暂存后又改了文件，记得重新 `git add`。
- 项目共用的忽略规则放在根目录的 `.gitignore` 里，例如 `.env`、`.venv/` 和 `__pycache__/`。

</details>

## Git 首次上传

新项目只需做一次。先在 GitHub 创建空仓库，再到本地项目根目录执行。把 `<仓库地址>` 换成仓库的 HTTPS 地址。

```powershell
git init                           # 初始化本地仓库
git branch -M main                 # 将当前分支命名为 main
git status                         # 检查准备上传的文件
git add .                          # 暂存项目文件
git commit -m "初始化项目"         # 创建首次提交
git remote add origin <仓库地址>   # 关联 GitHub 仓库
git push -u origin main            # 首次推送，之后可直接用 git push
```

## Markdown 相对路径

Markdown 里的相对路径从**当前笔记所在的文件夹**算起。PowerShell 命令里的相对路径从 `pwd` 显示的目录算起。

| 在本章 `Notes.md` 里 | 写法 |
| --- | --- |
| 嵌入本章配图 | `![Git 流程图](assets/images/git-workflow.svg)` |
| 链接到上一级的索引 | `[返回学习索引](../Learning_Log.md)` |
