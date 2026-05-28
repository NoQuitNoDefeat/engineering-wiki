# Git 纯净历史提取与跨域单次推送指南（公开教程版）

## 🎯 核心场景

在保留原有 GitHub 远程仓库历史不变的前提下，从本地仓库中提取一个**无历史包袱的纯净代码快照**，并将其**单次推送**到极狐 GitLab，作为全新项目的 `main` 分支。

整个过程的目标是：

- 不改动原 GitHub 仓库历史；
- 不向本地 `.git/config` 写入极狐 GitLab 远程仓库配置；
- 不长期保留临时分支；
- 操作完成后，本地仓库恢复整洁状态。

---

## 🧩 占位符说明

本文中的具体账号、仓库名、分组名、私钥文件名和 Commit ID 均使用占位符表示。实际使用时，请根据自己的环境替换。

| 占位符 | 含义 |
|---|---|
| `<SSH_HOST_ALIAS>` | 本地 `~/.ssh/config` 中配置的 SSH Host 别名 |
| `<YOUR_PRIVATE_KEY>` | 用于访问极狐 GitLab 的本地 SSH 私钥文件名 |
| `<GROUP_OR_USERNAME>` | 极狐 GitLab 上的组织名、分组名或用户名 |
| `<TARGET_REPO>` | 极狐 GitLab 上的目标仓库名 |
| `<SOURCE_COMMIT_ID>` | 希望导出的本地 Git 快照对应的 Commit ID |
| `<TEMP_BRANCH>` | 临时孤立分支名 |
| `<DEFAULT_BRANCH>` | 本地日常开发主分支名，例如 `main` 或 `master` |
| `<REMOTE_BRANCH>` | 目标远程分支名，例如 `main` |

---

## 🛠️ 前置要求

本地 `~/.ssh/config` 文件中已经配置好目标极狐 GitLab 仓库的 SSH 路由信息及私钥。例如：

```ssh-config
Host <SSH_HOST_ALIAS>
  HostName jihulab.com
  User git
  IdentityFile ~/.ssh/<YOUR_PRIVATE_KEY>
  IdentitiesOnly yes
  AddKeysToAgent yes
  UseKeychain yes
  PreferredAuthentications publickey
```

说明：

- `<SSH_HOST_ALIAS>` 是自定义 SSH 别名；
- `IdentityFile` 指向用于访问极狐 GitLab 的本地私钥；
- 后续推送时将直接使用该 SSH 别名，不需要额外执行 `git remote add`。

---

## 🚀 标准操作工作流

### 第一步：提取纯净代码节点，切断历史

在当前 Git 仓库中，基于目标快照创建一个**无父节点的孤立分支**。

```bash
# --orphan 表示创建一条没有历史记录的新时间线
# <SOURCE_COMMIT_ID> 替换为目标快照对应的 Commit ID
git checkout --orphan <TEMP_BRANCH> <SOURCE_COMMIT_ID>
```

执行后，本地工作区会切换到该 Commit 对应的文件状态，但新分支 `<TEMP_BRANCH>` 不继承该 Commit 之前的任何历史。

建议检查当前状态：

```bash
git status
```

如需确保所有文件都被纳入首次提交，可以执行：

```bash
git add -A
```

---

### 第二步：完成首次本地提交，生成根节点

将当前代码快照提交为这条全新时间线的第一个 Commit，也就是 Root Commit。

```bash
git commit -m "Initial commit: project snapshot"
```

此时，`<TEMP_BRANCH>` 分支已经是一条干净的新历史线，只包含一个初始提交。

---

### 第三步：一次性跨平台推送，避免本地 remote 残留

无需执行 `git remote add`，直接使用 SSH 别名和仓库路径完成一次性推送。

```bash
# 格式：git push <SSH_HOST_ALIAS>:<GROUP_OR_USERNAME>/<TARGET_REPO>.git <TEMP_BRANCH>:<REMOTE_BRANCH>
git push <SSH_HOST_ALIAS>:<GROUP_OR_USERNAME>/<TARGET_REPO>.git <TEMP_BRANCH>:<REMOTE_BRANCH>
```

含义说明：

- `<SSH_HOST_ALIAS>`：`~/.ssh/config` 中配置的 SSH Host 别名；
- `<GROUP_OR_USERNAME>/<TARGET_REPO>.git`：极狐 GitLab 上的目标仓库路径；
- `<TEMP_BRANCH>:<REMOTE_BRANCH>`：将本地临时孤立分支推送为远程目标分支。

该方式不会在本地 `.git/config` 中留下新的 remote 配置。

---

### 第四步：删除本地临时分支，恢复现场

确认极狐 GitLab 端已经成功接收代码后，切回日常开发分支，并删除临时孤立分支。

```bash
# 1. 切换回日常开发主分支，按实际情况可能是 main 或 master
git checkout <DEFAULT_BRANCH>

# 2. 强制删除临时孤立分支
git branch -D <TEMP_BRANCH>
```

执行完毕后，本地仓库恢复日常开发状态，不再保留临时孤立分支。

---

## 🧠 核心原理解析

### 1. `--orphan` 的无父节点特性

普通 Git 分支会继承原有提交历史，而 `git checkout --orphan` 会创建一条新的时间线。

这条时间线没有父 Commit，适合用于：

- 发布纯净开源版；
- 导出某个实验版本的干净快照；
- 将私有仓库中的特定状态迁移到另一个平台；
- 避免将完整历史、旧文件、敏感提交记录一并带到新仓库。

### 2. 与原远程仓库的隔离性

只要不向原远程仓库，例如 `origin`，执行推送，原远程仓库就不会感知本地新建的临时孤立分支。

也就是说，本地创建孤立分支、提交 Root Commit、推送到另一个 Git 托管平台，并不会影响原 GitHub 仓库。

### 3. 去 `remote` 化的一次性推送

`remote` 本质上只是高频访问远程仓库时使用的快捷书签。

对于这种一次性投递任务，直接使用：

```bash
git push <SSH_HOST_ALIAS>:<GROUP_OR_USERNAME>/<TARGET_REPO>.git <TEMP_BRANCH>:<REMOTE_BRANCH>
```

即可完成跨平台推送，不需要额外添加：

```bash
git remote add <REMOTE_NAME> <REMOTE_URL>
```

因此，本地 `.git/config` 不会写入新的远程仓库配置。

---

## ✅ 最终检查命令

推送完成后，可以用以下命令确认本地没有新增 remote：

```bash
git remote -v
```

也可以确认临时分支已删除：

```bash
git branch
```

正常情况下，只应看到日常开发分支，不应再看到 `<TEMP_BRANCH>`。

---

## ⚠️ 注意事项

1. 推送前务必确认目标极狐 GitLab 仓库路径正确。
2. 如果目标仓库的 `<REMOTE_BRANCH>` 分支已经存在，直接推送可能被拒绝，需要根据实际情况决定是否使用强制推送。
3. 若需要强制覆盖远程分支，建议使用更安全的：

```bash
git push --force-with-lease <SSH_HOST_ALIAS>:<GROUP_OR_USERNAME>/<TARGET_REPO>.git <TEMP_BRANCH>:<REMOTE_BRANCH>
```

4. 删除临时分支前，建议先在极狐 GitLab 页面确认代码已经完整上传。
5. 如果目标快照中存在不希望公开的文件，应在首次提交前检查并删除，再执行 `git add -A` 和 `git commit`。

---

## 📌 一页版命令汇总

```bash
# 1. 基于指定 Commit 创建无历史孤立分支
git checkout --orphan <TEMP_BRANCH> <SOURCE_COMMIT_ID>

# 2. 检查状态并确保文件进入暂存区
git status
git add -A

# 3. 生成新历史线的 Root Commit
git commit -m "Initial commit: project snapshot"

# 4. 不添加 remote，直接推送到极狐 GitLab
git push <SSH_HOST_ALIAS>:<GROUP_OR_USERNAME>/<TARGET_REPO>.git <TEMP_BRANCH>:<REMOTE_BRANCH>

# 5. 回到日常开发分支并删除临时分支
git checkout <DEFAULT_BRANCH>
git branch -D <TEMP_BRANCH>

# 6. 检查本地 remote 和分支状态
git remote -v
git branch
```

---

## 🔁 示例替换方式

假设你的实际情况如下：

- SSH 别名：`my-gitlab`
- 目标仓库路径：`my-group/example-project.git`
- 临时分支：`clean-state`
- 远程分支：`main`
- 目标 Commit：`abcdef1234567890`

则对应命令可以写成：

```bash
git checkout --orphan clean-state abcdef1234567890
git add -A
git commit -m "Initial commit: project snapshot"
git push my-gitlab:my-group/example-project.git clean-state:main
git checkout main
git branch -D clean-state
```

以上示例中的名称仅用于说明，不代表真实账号或真实仓库。
