---
name: find-skills
description: 帮助用户发现和安装 agent 技能，当用户问"如何做 X"、"找 X 的技能"、"有没有能做 X 的技能"或表示想要扩展能力时使用。当用户正在寻找可能作为可安装技能存在的功能时，应使用此技能。
---

# 查找技能

此技能帮助你从开放的 agent 技能生态系统中发现和安装技能。

## 何时使用此技能

当用户有以下行为时使用此技能：

- 问"如何做 X"，其中 X 可能是已有现成技能的常见任务
- 说"帮我找 X 的技能"或"有没有 X 的技能"
- 问"你能做 X 吗"，其中 X 是一种专业化能力
- 表示想要扩展 agent 能力
- 想要搜索工具、模板或工作流
- 提到希望在某些特定领域获得帮助（设计、测试、部署等）

## 什么是 Skills CLI？

Skills CLI (`npx skills`) 是开放 agent 技能生态系统的包管理器。技能是模块化包，通过专业知识、工作流和工具来扩展 agent 的能力。

**关键命令：**

- `npx skills find [query]` - 交互式或按关键字搜索技能
- `npx skills add <package>` - 从 GitHub 或其他来源安装技能
- `npx skills check` - 检查技能更新
- `npx skills update` - 更新所有已安装的技能

**浏览技能：** https://skills.sh/

## 如何帮助用户查找技能

### 第 1 步：理解需求

当用户请求帮助时，识别：

1. 领域（例如 React、测试、设计、部署）
2. 具体任务（例如编写测试、创建动画、审查 PR）
3. 是否是一个足够常见的任务，很可能已有技能存在

### 第 2 步：先查看排行榜

在运行 CLI 搜索之前，先查看 [skills.sh 排行榜](https://skills.sh/)，看看是否已有该领域的知名技能存在。排行榜按总安装量排序，展示最受欢迎和经过实战检验的选项。

例如，Web 开发的热门技能包括：
- `vercel-labs/agent-skills` — React、Next.js、网页设计（各 100K+ 安装量）
- `anthropics/skills` — 前端设计、文档处理（100K+ 安装量）

### 第 3 步：搜索技能

如果排行榜没有覆盖用户的需求，运行查找命令：

```bash
npx skills find [query]
```

例如：

- 用户问"如何让我的 React 应用更快？" → `npx skills find react performance`
- 用户问"你能帮我做 PR 审查吗？" → `npx skills find pr review`
- 用户说"我需要创建 changelog" → `npx skills find changelog`

### 第 4 步：推荐前先验证质量

**不要仅凭搜索结果推荐技能。** 务必验证：

1. **安装量** — 优先选择 1K+ 安装量的技能。对低于 100 的要谨慎。
2. **来源声誉** — 官方来源（`vercel-labs`、`anthropics`、`microsoft`）比未知作者更可信。
3. **GitHub stars** — 检查源仓库。来自少于 100 stars 仓库的技能应持怀疑态度。

### 第 5 步：向用户展示选项

找到相关技能后，向用户展示：

1. 技能名称及其功能
2. 安装量和来源
3. 他们可以运行的安装命令
4. 在 skills.sh 上了解更多信息的链接

示例回复：

```
我找到了一个可能有帮助的技能！"react-best-practices" 技能提供
来自 Vercel Engineering 的 React 和 Next.js 性能优化指南。
（185K 安装量）

安装方法：
npx skills add vercel-labs/agent-skills@react-best-practices

了解更多：https://skills.sh/vercel-labs/agent-skills/react-best-practices
```

### 第 6 步：提供安装帮助

如果用户想要继续，你可以为他们安装技能：

```bash
npx skills add <owner/repo@skill> -g -y
```

`-g` 标志表示全局安装（用户级别），`-y` 跳过确认提示。

## 常见技能分类

搜索时，考虑以下常见分类：

| 分类       | 示例查询                                  |
| ---------- | ----------------------------------------- |
| Web 开发   | react, nextjs, typescript, css, tailwind  |
| 测试       | testing, jest, playwright, e2e            |
| DevOps     | deploy, docker, kubernetes, ci-cd         |
| 文档       | docs, readme, changelog, api-docs         |
| 代码质量   | review, lint, refactor, best-practices    |
| 设计       | ui, ux, design-system, accessibility      |
| 生产力     | workflow, automation, git                 |

## 高效搜索技巧

1. **使用具体关键词**："react testing" 比只搜 "testing" 更好
2. **尝试替代术语**：如果 "deploy" 没结果，尝试 "deployment" 或 "ci-cd"
3. **检查热门来源**：许多技能来自 `vercel-labs/agent-skills` 或 `ComposioHQ/awesome-claude-skills`

## 未找到技能时

如果没有找到相关技能：

1. 告知未找到现有技能
2. 提出用通用能力直接帮助完成任务
3. 建议用户可以用 `npx skills init` 创建自己的技能

示例：

```
我搜索了与"xyz"相关的技能，但未找到匹配项。
我仍然可以直接帮你完成这个任务！需要我继续吗？

如果你经常做这类事情，可以创建自己的技能：
npx skills init my-xyz-skill
```
