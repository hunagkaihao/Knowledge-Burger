# 迁移外部仓库

## GitLab -> Gitea

1. 在**Gitea**创建迁移外部仓库

   ![迁移外部仓库](D:\Project\Knowledge-Burger\Picture\gitea\迁移外部仓库.png)

2. 选择需要迁移的外部仓库

   ![](D:\Project\Knowledge-Burger\Picture\gitea\外部仓库选择.png)

3. GitLab创建访问令牌

   ![](D:\Project\Knowledge-Burger\Picture\gitea\gitlab生成令牌.png)

4. 填写**URL**、**访问令牌**、**拥有者**、**仓库名称**、**描述**，点击迁移仓库

   ![](D:\Project\Knowledge-Burger\Picture\gitea\GitLab创建迁移.png)

## GitHub -> Gitea

1. 创建访问令牌。路径：**Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**

   ![](D:\Project\Knowledge-Burger\Picture\gitea\github生成令牌.png)

2. 其他步骤与上述一致。

# 同步仓库内容

1. 获取远程仓库`git remote -v`；

2. 添加需要同步更新的仓库`git remote add gitea https://你的Gitea地址/所有者/仓库名.git`；

3. 选择对应的仓库进行推送；

   ![](D:\Project\Knowledge-Burger\Picture\gitea\选择仓库.png)

注意：需要保证两处仓库的分支名一致。