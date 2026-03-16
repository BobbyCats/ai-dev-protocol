# 双 Agent 协作提示词模板

> 复制即用的提示词模板。在两个 Agent 之间传递任务时直接粘贴。
> 所有 `[占位符]` 需替换为实际值。

---

## 1. 给规划 Agent（Cursor）的提示词

### 场景 A：规划新任务

> **何时用**：你有一个新需求或功能，需要 Cursor 拆解为可执行的 plan。

```
我需要你帮我规划一个新任务：

【需求描述】
[用 2-3 句话描述你想要什么功能/修复/改进]

【相关上下文】
- 最新里程碑：docs/milestones/ 中最新的文件
- 任务目录：docs/tasks/
- 项目约定：AGENTS.md

请按 ai-dev-protocol/templates/task-plan.md 的格式，
在 docs/tasks/[NNN-task-slug]/ 下写一份 plan.md。
写完后给我 Codex 的开场提示词，我好直接复制过去。
```

### 场景 B：审查已完成的任务

> **何时用**：Codex 执行完任务，你把 report.md 带回来给 Cursor 审查。

```
Codex 已完成任务 [NNN]，请审查并给出下一步计划：
- 任务规格：docs/tasks/[NNN-task-slug]/plan.md
- 完成报告：docs/tasks/[NNN-task-slug]/report.md

请你：
1. 检查 report.md 中的改动是否符合 plan 要求
2. 检查代码质量（可读 report 中列出的文件）
3. 如有问题，说明需要修复什么
4. 如果通过，合入 develop 并规划下一个任务
5. 给我下一轮 Codex 的开场提示词
```

### 场景 C：纯规划讨论（不立刻分派任务）

> **何时用**：你有一个方向性的想法，想先讨论再决定怎么拆任务。

```
我想讨论一下接下来的开发方向：

[描述你的想法、遇到的问题、或想改进的方面]

请结合当前项目状态给出建议：
- 最新里程碑：docs/milestones/
- 已完成任务：docs/tasks/
- 项目约定：AGENTS.md

先不写 plan，我们讨论清楚了再决定。
```

---

## 2. 给执行 Agent（Codex）的提示词

### 场景 A：执行新任务（标准流程）

> **何时用**：Cursor 已写好 plan.md，你需要把它交给 Codex 执行。

```
你是本项目的开发者 Agent。请先读以下文件建立上下文：
1. AGENTS.md（项目约定与红线）
2. docs/tasks/[NNN-task-slug]/plan.md（本次任务规格书）

按照 plan.md 中的步骤执行，不要自行扩大范围。
完成后在同一目录写 report.md，格式参考 ai-dev-protocol/templates/task-report.md。
分支名：按 plan.md 中指定的分支名。
```

### 场景 B：修复审查中发现的问题

> **何时用**：Cursor 审查后发现问题，需要 Codex 修复。

```
你是本项目的开发者 Agent。先读以下文件：
1. AGENTS.md（项目约定与红线）
2. docs/tasks/[NNN-task-slug]/plan.md（原始任务规格书）
3. docs/tasks/[NNN-task-slug]/report.md（上一轮完成报告）

Cursor 审查后发现以下问题需要修复：

[粘贴 Cursor 给出的修复要求]

请在原分支上修复以上问题，完成后更新 report.md。
```

### 场景 C：小修复（无 plan，直接描述）

> **何时用**：问题很小很明确，不值得写完整 plan。

```
你是本项目的开发者 Agent。先读 AGENTS.md 了解项目约定。

请修复以下问题：
[直接描述要修复的内容，包括文件路径和期望行为]

修复后运行 pnpm check:quick 确认通过。
分支名：fix/[简短描述]
```

---

## 3. 完整工作循环示例

```
循环 1：
  你 → Cursor："我需要物料管理的批量导入功能"
  Cursor → 你：写好 plan.md + 给你 Codex 提示词
  你 → Codex：粘贴提示词
  Codex → 你：执行完成，report.md 已写好
  你 → Cursor："Codex 完成了，请审查"（用场景 B 提示词）
  Cursor → 你：审查通过 + 合入 + 下一个 plan + 新提示词

循环 2：
  你 → Codex：粘贴上一轮 Cursor 给的提示词
  ...（重复）
```

---

## 4. 提示词使用技巧

- **不要修改提示词中的指令结构**，只替换 `[占位符]` 部分
- **Cursor 场景 B 是最常用的**——每次 Codex 做完任务都用这个
- **Cursor 每次审查完会自动给你下一轮的 Codex 提示词**，所以你只需要复制粘贴
- **如果 Codex 遇到阻碍**，它会在 report.md 中说明，Cursor 会在审查时处理
- **小修复可以跳过 plan**，但建议仍然让 Codex 写 report 以保持记录

---

*此模板由 [AI Dev Protocol](https://github.com/BobbyCats/ai-dev-protocol) 提供*
