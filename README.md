# AI Dev Protocol

**Agent 无关的 AI 辅助开发协议** — 让任何 AI Agent（Cursor、Codex、Claude、GPT 等）在任何项目中都能快速上手并高效协作。

## 这是什么？

一套轻量的结构化开发协议，核心是**问答式入职流程**：Agent 先自学方法论，再扫描项目，然后向用户提问，最终生成适配当前项目的开发配置，再开始正式工作。

## 为什么需要它？

- **无方法论的 Agent**：写什么算什么，质量不稳定，风格不统一
- **规则太多的方法论**：Agent 读不完，或死板照搬不适合当前项目的规则
- **这个协议的做法**：最少的文字，最关键的问题，让 Agent 和用户共同决定适合当前项目的约束

## 适用场景

- **新项目启动**：Agent 从零建立项目约定
- **接手已有项目**：Agent 快速理解现有规范再开始工作
- **多 Agent 协作**：一个 Agent 写 plan，另一个执行后写 report，统一的交接格式消除切换摩擦
- **个人/团队复用**：带着这个包到任何项目，立刻有一致的开发纪律

## 快速开始

**方式 1：直接复制（推荐）**

把 `ai-dev-protocol/` 目录放进你的项目根目录，然后告诉 Agent：

```
请先读 ai-dev-protocol/ONBOARDING.md，然后按协议完成入职。
```

Agent 会自动扫描项目并向你提问，回答后生成项目配置并开始工作。

**方式 2：多 Agent 协作**

如果你用两个 Agent（比如 Cursor 做规划 + Codex 做执行）：

1. 规划 Agent 按 `templates/task-plan.md` 格式写任务规格书
2. 执行 Agent 读 ONBOARDING.md 的"执行模式"章节，按 plan 执行
3. 执行完成后按 `templates/task-report.md` 格式写完成报告
4. 规划 Agent 审查 report，写下一轮 plan

每一步要用的提示词都在 `templates/prompts.md` 里，复制即用。

## 目录说明

```
ai-dev-protocol/
├── README.md                   # 本文件：协议简介
├── ONBOARDING.md               # 核心：Agent 入职问答协议 + 执行模式
├── principles/                 # 通用开发原则（Agent 自学用）
│   ├── code-quality.md         #   代码质量：命名、函数设计、禁止项
│   ├── git-workflow.md         #   Git：分支、提交、禁止操作
│   ├── quality-gates.md        #   质量门：quick / precommit / ship
│   └── documentation.md        #   文档：什么该写、什么不该写
├── templates/                  # 项目配置模板
│   ├── AGENTS.md.template      #   项目级 Agent 指南（入职时生成）
│   ├── project-context.md      #   项目上下文快照（访谈结论）
│   ├── milestone-closeout.md   #   里程碑交接文档
│   ├── task-plan.md            #   任务规格书（多 Agent 协作用）
│   ├── task-report.md          #   任务完成报告（多 Agent 协作用）
│   └── prompts.md              #   提示词模板（开新会话时直接复制）
├── adapters/                   # 技术栈适配参考
│   ├── react-node-monorepo.md  #   React + Node + TypeScript monorepo
│   └── python-fastapi.md       #   Python + FastAPI
└── examples/
    └── sorvale-summary.md      #   真实项目参考案例
```

## 设计原则

- **问答优于规则堆砌**：问题比文档更高效地获取上下文
- **Agent 无关**：不依赖任何特定平台或 Agent 类型
- **最小化**：每个文件只包含真正必要的内容
- **可扩展**：通过 `adapters/` 适配不同技术栈，通过 `templates/` 适配不同协作模式

## 贡献

欢迎提交 Issue 和 PR。特别欢迎：
- 新的技术栈适配器（`adapters/`）
- 真实项目使用案例（`examples/`）
- 入职访谈问题的改进建议

## 许可证

MIT
