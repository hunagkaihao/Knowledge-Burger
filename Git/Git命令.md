# Git 命令

**切换分支**

```bash
git checkout 分支名
```

**新建分支**

```bash
git checkout -b 新分支名
```

**显示分支**

```bash
git branch        # 列出本地分支，* 表示当前分支
git branch -r     # 列出本地已记录的远程分支
git branch -a     # 列出本地和远程分支
```

**获取远程仓库**

```bash
git remote -v
```

**添加远程仓库**

```bash
git remote add gitea https://你的Gitea地址/所有者/仓库名.git
```

**仓库名更新**

```bash
git remote set-url gitea "<新的 Gitea 克隆地址>"
```

**删除远程仓库**

```bash
git remote remove origin
```

**删除远程仓库分支**

```bash
git branch -d 分支名
git push origin --delete 分支名
```

**查看修改状态**

```bash
git status
```

- **红色**的文件表示已修改但还没准备好提交。
- **绿色**的文件表示已经放入“暂存区”，准备提交。

