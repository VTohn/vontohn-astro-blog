---
title: "Git使用"
published: 2026-11-29
description: "给CPU集训小组写的git使用教程"
image: ""
tags: ["Git", "GitHub", "教程"]
category: "技术"
draft: false
lang: ""
---

## 规划的目录

second_phase_cqupt/\
├── .gitignore\
├── README.md\
├── 工程一/\
│ └── ...\
├── 工程二/\
│ └── ...\
└── 工程三/\
 └── ...

我打算按照以上目录来建立我们的git仓库。

## 第一次下载

因为我们需要在同一个文件夹下管理git项目，所以我们三个人的工程都需保存在这个项目目录下。

```powershell
cd D:\
git clone https://github.com/VTohn/second_phase_cqupt
```

执行以上命令，就成功地克隆了（clone）这个仓库至**D盘根目录**。\
_git clone \<URL> 是克隆指令，将URL所指向的远程仓库克隆到当前目录_

## git 基础

Git 可以被用来保存代码的修改历史，也让三个人能交换各自的修改。每个人的电脑上都有一份本地仓库，大家通过同一个远程仓库同步。\
在这里，我们使用的远程仓库是github服务器。也就是说，github网站在它们的服务器里面是有一份我们代码和我们完整的提交历史的。

| git位置  | 指令             | 行为                               | 说明                                   |
| -------- | ---------------- | ---------------------------------- | -------------------------------------- |
| 工作区   | 项目本身的文件夹 | 我们在其中离线地修改代码           | 跟正常工作没有区别                     |
| 暂存区   | add              | 将工作区中的指定文件提交到暂存区中 | 暂存区的内容将通过commit提交给本地仓库 |
| 本地仓库 | commit           | 将暂存区中所有内容移交到本地仓库   | 到这里就完整地完成了一次版本管理       |
| 远端仓库 | push             | 将本地仓库的提交发送到远程仓库     | 其他人可以从远程仓库下载你的历史提交   |

**注意：所有的git操作都需要在命令前添加 git**\
**比如：git add README.md** _将README.md添加到暂存区中_

## 一次提交

```PowerShell
cd D:\second_phase_cqupt\       #打开文件夹
git pull origin main            #从远程分支下面下载并合并新的提交

                                #在一通编辑过后，需要上传提交

git add 工程\                   #添加你自己的工程，或者使用git add . 暂存当前目录及其子目录中的新增、修改和删除
git commit -m "你的提交说明"    #写提交说明。规范一些最好，胡乱写也没啥问题。
git pull origin main            #重新pull一遍，以免有人在你coding期间push了一遍
git push origin main            #直接提交到远程仓库
```

至此，你就完成了一次完成的编辑和提交。

需要注意的是:\

- pull和push指令后的 `origin` 是远程仓库名，`main` 是分支名。`git pull origin main` 把远程 `main` 的更新整合到当前本地分支，`git push origin main` 把本地 `main` 推送到远程 `main`。我们会在下一节介绍怎么省去它们。
- 先执行commit再pull。

## 配置

### 身份信息

实际上，在第一次执行 `git commit` 之前，你需要配置好你的身份信息。

```powershell
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

这是每次 commit 的作者信息。不配可能用系统默认值或报错，而且提交记录会不对。每人配自己的，不要共用。

### 认证凭证

在push到远端仓库之前，也需要你的认证凭证。有两种方式：SSH和PAT。\
我目前常用的是后一种，实际上SSH方式我也懒得去学习配置。不过理论上来说，SSH方式会更安全。\
~但是谁会在意我们这种小项目呢~

这一部分我简单地掠过了……我没怎么非常搞懂，可以根据AI工具查一下对应的步骤？

#### SSH

在github的config中生成密钥，把自己的公钥加到自己的 GitHub 账号：

```powershell
ssh-keygen -t ed25519 -C "你的邮箱"
```

#### HTTPS + PAT

每人用自己的 GitHub 用户名 + 自己生成的 PAT(Personal Access Token)，\
可以配 credential helper 存起来，避免每次输入。\
同样是在github的config中生成。

```powershell
git config --global credential.helper manager    # 或 osxkeychain / store
```

### 省略pull/push指令中的分支指定

在上一节中我大概介绍了这两个指令其后的两个参数是什么意思。当然如果我们并不需要非常复杂的分支(branch)管理，我们是可以用以下手段省略掉后面两个参数的指定。\
需要注意的是这里给出的方法是默认你直接推送到main分支。

#### 首次 push 时用 -u 建立

```bash
git push -u origin main
# 或
git push --set-upstream origin main
```

这条命令在推送的同时，会把本地的 main 和 origin/main 关联起来。成功执行一次之后，以后在这个分支上直接 git push 或 git pull 就可以了。

#### 给已有分支手动设置

如果本地分支已经存在，可以单独设置：

```bash
git branch --set-upstream-to=origin/main
```

#### 让 Git 自动建立（Git 2.37+）

执行一次全局配置：

```bash
git config --global push.autoSetupRemote true
```

## 需要说明的事项

- 我会创建一个.gitignore文件，说明有哪些还没被Git跟踪的文件需要忽略。比如综合出来的网表等，因其占用的空间非常大而且没有必要。请不要删去。
- 为了避免产生不必要的麻烦，也请尽量只把自己的工程目录交到暂存区和本地仓库。
- 请尽量不要用vivado打开别人的工程。如果需要查看，请用vscode。并且不要在你的电脑上保存。如果非要保存，请复制一份到其他地方。
- 如果产生冲突，请一定要查看冲突处理章节！！！
- 不要git push -f ！！！这可能改变别人的修改！！！

## 冲突处理

当你和队友修改了同一文件的相同位置，或一人删除了另一人正在修改的文件时，`git pull` 可能会报冲突。以在本地 `main` 上合并远程更新为例，先 `git add`、`git commit` 保存自己的修改，再执行 `git pull --no-rebase origin main`。这里的 `--no-rebase` 表示使用合并方式同步，下文按这种方式处理。

### 1. 找到冲突文件

```powershell
git status
```

查看 `Unmerged paths` 下列出的文件。如果在 `git push origin main` 时收到 `non-fast-forward` 或 `fetch first`，先运行 `git pull --no-rebase origin main` 同步，出现冲突后再按下面的步骤处理。

### 2. 确定要保留的内容

用 VS Code 打开冲突文件。文本冲突通常会标出两边的修改，例如：

```text
<<<<<<< HEAD
assign ready = idle;
=======
assign ready = idle && enable;
>>>>>>> origin/main
```

在本节的合并流程里，`<<<<<<< HEAD` 和 `=======` 之间是本地修改，`=======` 和 `>>>>>>>` 之间是拉取进来的修改。确认预期行为后，保留其中一边，或手动把两边的改动合在一起，然后删除三行冲突标记并保存。涉及队友的工程、Vivado 工程文件或无法直接编辑的二进制文件时，先和对应的同学确认保留哪个版本。遇到删除冲突时，确认文件是否还需要保留。

### 3. 暂存、检查并推送

在仓库根目录运行下面的命令，把示例路径换成实际解决的文件。若确认应删除某个冲突文件，用 `git rm -- "文件路径"` 标记删除。

```powershell
git add -- "工程一/rtl/top.v"
git status
git diff --cached --check
```

确认 `git status` 已经没有 `Unmerged paths`，并检查有没有残留的冲突标记。涉及 RTL 或工程配置时，做一次相关的仿真或构建检查。确认无误后完成合并并推送。

```powershell
git commit -m "合并远程更新并解决冲突"
git push origin main
```

### 4. 需要取消时

合并尚未提交时，可以用 `git merge --abort` 退出本次合并，这次为解决冲突做的改动会丢失。若 `git status` 显示正在进行的是 rebase（例如运行了 `git pull --rebase`），解决并暂存每一轮冲突后用 `git rebase --continue` 继续，直到 rebase 完成再推送。需要放弃这次 rebase 时用 `git rebase --abort`。推送再次被拒绝时，先检查并同步远程的新提交，避免使用 `git push -f` 覆盖队友的提交。
