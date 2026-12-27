# 图形化

**链接**：https://github.com/Graphify-Labs/graphify

请重启 对应AI代理 使配置生效，然后在项目中执行 ``/graphify .`` 即可生成知识图谱。

# 超能力

链接：[GitHub - obra/superpowers：一个有效的代理技能框架和软件开发方法论。·GitHub](https://github.com/obra/superpowers)

# 封装技能

## **1. 先跑通一次完整流程（不要急着写 Skill）**

先在 Codex 里用自然语言，把你想封装的任务完整做一遍。
比如你想封装一个“Git 提交与推送排查”的 Skill：

1. 把报错日志、Git 状态丢给 Codex。
2. 多轮对话，直到它帮你成功解决了问题。
3. **关键点**：在这个过程中，把你反复强调的规则（比如“先检查远程分支是否落后”、“不要强制推送 main 分支”）明确告诉它。

## **2. 让 Codex 自动生成 Skill**

流程跑通后，直接在当前对话框输入：

> “把刚才的流程固化成一个 Skill，命名为 git-push-troubleshoot，按标准格式生成 SKILL.md 和文件夹结构。放到XXX目录下。”

Codex 会调用内置的 `$skill-creator`，自动帮你生成标准的文件结构。

## **3. 手动微调 SKILL.md（核心）**

生成的 `SKILL.md` 是核心，你需要检查并微调以下两部分：

### **A. 元数据（决定什么时候触发）**

```
---
name: git-push-troubleshoot
description: 当 Git push 失败、遇到冲突或需要排查远程分支状态时使用。
---
```

- **description 必须写准**：Codex 靠这句话判断要不要调用这个 Skill。写得越具体，触发越精准。

### **B. 正文指令（决定怎么做）**

把刚才对话中你总结的“排查步骤”写进去：

```
## 执行步骤
1. 先运行 `git status` 和 `git log --oneline -5` 确认当前状态。
2. 检查远程分支：`git fetch origin` 然后对比本地与远程差异。
3. 如果有冲突，列出冲突文件，询问用户是保留本地还是远程。
4. 推送前必须确认：不强制推送 main/master 分支。
```

## **4. 放到正确的位置**

Codex 支持两个层级的 Skill 存放：

|        层级        |                 路径                  |                   适用场景                    |
| :----------------: | :-----------------------------------: | :-------------------------------------------: |
| **用户级**（全局） |          `~/.codex/skills/`           | 你个人的通用工作流（如 Git 排查、服务器部署） |
| **仓库级**（项目） | `.codex/skills/` 或 `.agents/skills/` |    特定项目的规范（如某个 Vue 组件的写法）    |

把你生成的 Skill 文件夹放到对应目录下，**重启 Codex 或新开一个对话**即可生效。

## **5. 调用方式**

- **显式调用**（推荐）：输入 `$git-push-troubleshoot`，精准触发，不浪费 Token。
- **隐式调用**：直接说“我 Git push 报错了，帮我看看”，Codex 会自动匹配 description 并调用。

