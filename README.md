# Superpowers Skills 🚀

一套面向 AI 编程代理（Claude Code / Codex / Reasonix 等）的专业技能包，涵盖开发全流程。

## 安装

### 一键全局安装（推荐）

```bash
npx skills add <your-username>/superpowers-skills -g -y
```

### 只安装指定 skill

```bash
npx skills add <your-username>/superpowers-skills --skill brainstorming diagnose tdd -g -y
```

### 查看仓库中所有可用 skill

```bash
npx skills add <your-username>/superpowers-skills --list
```

## 技能列表（46 个）

### 🥇 开发核心

| 技能 | 描述 |
|------|------|
| `brainstorming` | 在任何创造性工作之前必须使用——探索用户意图、需求和设计 |
| `tdd` / `test-driven-development` | 红-绿-重构循环的测试驱动开发 |
| `diagnose` | 针对疑难bug和性能退化的有序诊断循环 |
| `systematic-debugging` | 遇到任何bug、测试失败或意外行为时的系统化调试 |
| `ui-design` | UI样式修改的结构化协作流程 |

### 📋 计划与执行

| 技能 | 描述 |
|------|------|
| `writing-plans` | 将需求转化为详细的实施计划 |
| `executing-plans` | 在独立会话中按审查检查点逐步执行计划 |
| `subagent-driven-development` | 用子agent并行执行包含独立任务的实施计划 |
| `dispatching-parallel-agents` | 面对多个独立任务时并行派遣子agent |
| `prototype` | 构建一次性原型以在正式投入前完善设计 |

### 🔍 代码审查

| 技能 | 描述 |
|------|------|
| `review` | 从固定点开始双轴（标准+规格）并行审查 |
| `requesting-code-review` | 完成任务后请求代码审查 |
| `receiving-code-review` | 收到审查反馈后技术严谨地评估和回应 |
| `verification-before-completion` | 声称完成前必须运行验证命令——永远先有证据再下断言 |

### 🏗️ 架构与重构

| 技能 | 描述 |
|------|------|
| `improve-codebase-architecture` | 发现代码库中的架构深化机会 |
| `request-refactor-plan` | 通过访谈创建详细重构计划，拆分为小提交 |
| `design-an-interface` | 为模块生成多个截然不同的接口设计方案 |
| `grill-me` | 对计划或设计进行持续追问直到达成共识 |
| `grill-with-docs` | 基于领域模型对计划进行拷问并更新文档 |

### 📝 Issue 与文档

| 技能 | 描述 |
|------|------|
| `to-issues` | 将计划拆分为可独立认领的垂直切片issue |
| `to-prd` | 将对话上下文转化为PRD并发布到issue tracker |
| `triage` | 通过状态机对issue进行分类管理 |
| `qa` | 交互式QA会话，以对话方式报告bug并提交issue |
| `ubiquitous-language` | 提取DDD风格的统一语言词汇表 |

### 🔧 工具与配置

| 技能 | 描述 |
|------|------|
| `setup-pre-commit` | 设置Husky pre-commit钩子（Prettier+类型检查+测试） |
| `git-guardrails-claude-code` | 设置钩子拦截危险的git命令 |
| `using-git-worktrees` | 确保功能开发在隔离工作区中进行 |
| `finishing-a-development-branch` | 开发完成后提供合并/PR/清理的结构化选项 |
| `find-skills` | 发现和安装更多agent技能 |
| `write-a-skill` | 创建新的agent技能 |
| `writing-skills` | 用TDD方式编写和验证技能 |

### ✍️ 写作辅助

| 技能 | 描述 |
|------|------|
| `edit-article` | 编辑和改进文章 |
| `writing-beats` | 以节拍旅程方式组织文章 |
| `writing-fragments` | 挖掘碎片化写作素材 |
| `writing-shape` | 将素材塑造成可发布文章 |

### 🎓 学习与其他

| 技能 | 描述 |
|------|------|
| `teach` | 教授用户新技能或概念 |
| `scaffold-exercises` | 创建练习目录结构 |
| `caveman` | 超压缩沟通模式，减少75%token消耗 |
| `zoom-out` | 跳出细节给出全局视角 |
| `handoff` | 将对话压缩为交接文档 |
| `obsidian-vault` | 管理Obsidian笔记 |
| `migrate-to-shoehorn` | 迁移测试中的类型断言 |
| `muapi-url-to-design` | 分析网站URL生成重新设计UI |
| `setup-matt-pocock-skills` | 设置工程技能的issue tracker上下文 |
| `using-superpowers` | 技能系统入口 |

## 使用方式

安装后，在你的 AI 编程代理中直接使用对应命令即可：

```
/brainstorming    # 开始一个新功能的设计
/diagnose         # 调试一个疑难bug
/tdd              # 用测试驱动开发
/review           # 审查代码变更
/ui-design        # 修改UI样式
```

## 许可

MIT
