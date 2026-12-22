# 学习笔记 · 命令速查

## PowerShell 文件操作

![PowerShell 命令速查，按查看、切换目录、新建、复制与移动分组](01_python_basics/assets/images/powershell-commands.svg)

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

![Git 提交流程，从工作区用 git add 暂存，用 git commit 提交到本地仓库，再用 git push 推送到 GitHub](01_python_basics/assets/images/git-workflow.svg)

<details>
<summary>展开查看可复制的命令</summary>

```powershell
git status                    # 查看哪些文件有改动
git add Learning_Log.md       # 暂存指定文件
git add 01_python_basics/assets/images/  # 笔记有新配图时，一起暂存
git commit -m "更新学习笔记"  # 将暂存的改动保存为一个版本
git push                      # 推送到 GitHub
```

- 要暂存当前目录及子目录的全部改动，用 `git add .`。暂存后又改了文件，记得重新 `git add`。
- 项目共用的忽略规则放在根目录的 `.gitignore` 里，例如 `.env`、`.venv/` 和 `__pycache__/`。

</details>

## Git 首次上传（新项目只做一次）

先在 GitHub 创建空仓库，再到本地项目根目录执行。把 `<仓库地址>` 换成仓库的 HTTPS 地址。

```powershell
git init                           # 初始化本地仓库
git branch -M main                 # 将当前分支命名为 main
git status                         # 检查准备上传的文件
git add .                          # 暂存项目文件
git commit -m "初始化项目"         # 创建首次提交
git remote add origin <仓库地址>   # 关联 GitHub 仓库
git push -u origin main            # 首次推送，之后可直接用 git push
```
