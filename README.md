# AI Dev Protocol

**Agent 无关的 AI 辅助开发协议** — 让任何 AI Agent（Cursor、Codex、Claude、GPT 等）在任何项目中都能快速上手并高效协作。

## 这是什么？

一套轻量的结构化开发协议，核心是**问答式入职流程**：Agent 先自学方法论，再扫描项目，然后向用户提问，最终生成适配当前项目的开发配置，再开始正式工作。

## 为什么需要它？

- **无方法论的 Agent**：写什么算什么，质量不稳定，风格不统一
- **规则太多的方法论**：Agent 读不完，或死板照搬不适合当前项目的规则
- **这个协议的做法**：最少的文字，最关键的问题，让 Agent 和用户共同决定适合当前项目的约束

## 适用场景

- 新项目启动：Agent 从零建立项目约定
- 接手已有项目：Agent 快速理解现有规范再开始工作
- 多 Agent 协作：统一的上下文格式，减少切换摩擦
- 个人/团队复用：带着这个包到任何项目，立刻有一致的开发纪律

## 快速开始

1. 把 `ai-dev-protocol/` 放进你的项目根目录
2. 告诉 Agent："请先读 `ai-dev-protocol/ONBOARDING.md`，然后按协议完成入职"
3. Agent 会自动扫描项目并向你提问
4. 回答问题后，Agent 生成项目配置并开始工作

## 目录说明

```
ai-dev-protocol/
├── README.md           # 本文件：协议简介
├── ONBOARDING.md       # 核心：Agent 入职问答协议
├── principles/         # 通用开发原则（Agent 自学用）
│   ├── code-quality.md
│   ├── git-workflow.md
│   ├── quality-gates.md
│   └── documentation.md
├── templates/          # 项目配置模板
│   ├── AGENTS.md.template
│   ├── project-context.md
│   └── milestone-closeout.md
├── adapters/           # 技术栈适配参考
│   ├── react-node-monorepo.md
│   └── python-fastapi.md
└── examples/
    └── sorvale-summary.md   # 朔野项目作为参考案例
```

## 设计原则

- **问答优于规则堆砌**：问题比文档更高效地获取上下文
- **Agent 无关**：不依赖任何特定平台或 Agent 类型
- **最小化**：每个文件只包含真正必要的内容
- **可开源**：协议本身不含项目机密，可直接公开分享
