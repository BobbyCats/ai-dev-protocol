# 参考案例：朔野 Sorvale

> 朔野是 AI Dev Protocol 的第一个参考案例项目。本文件是项目摘要，展示协议在实际项目中的应用效果。

## 项目简介

- **名称**：朔野 Sorvale
- **定位**：配方驱动型行业（烘焙/茶饮/餐饮）的 AI-Native 经营管理平台
- **核心功能**：配方管理 → 成本精算 → 生产排期 → 采购建议 → 经营分析
- **技术栈**：React 19 + Vite + TypeScript / Node.js 22 + Express 5 + Drizzle ORM + PostgreSQL

## 协议应用情况

### 技术栈适配
使用了 `adapters/react-node-monorepo.md` 适配器，项目结构：
- `apps/web/`：前端 SPA
- `apps/api/`：后端 API
- `packages/shared/`：Zod schema、i18n 翻译文件、共享类型

### 确认的红线（来自访谈）
- **多租户隔离**：所有业务表查询必须带 `company_id`
- **软删除**：业务数据一律软删除（`deleted_at`），禁止物理 DELETE
- **i18n**：所有用户可见文案走 `t('key')`，禁止 JSX 中直接写中文
- **UI 库**：仅用 shadcn/ui + Radix，禁止 Ant Design / MUI
- **视觉风格**：暖色自然主义（#5D4037 棕木 / #D4A373 金棕 / #F9F8F6 亚麻）
- **安全**：bcrypt cost >= 12，JWT Access Token <= 15min

### 质量门命令
```bash
pnpm check:quick      # lint + unit test
pnpm check:precommit  # lint + build + unit test
pnpm check:ship       # precommit + E2E
```

### 开发节奏
稳步推进（质量门严格，改动有测试覆盖，每个功能阶段有里程碑文档）

## 经验教训

### 做得好的
- 每个功能阶段有里程碑交接文档，接手成本低
- bugfix-log 记录根因和修复方案，避免重踩坑
- 共享 Zod schema 让前后端类型一致

### 可以改进的
- 方法论文档过于详细，Agent 读完消耗大量 context
- walkthrough AI 视觉测试不稳定，不应作为主要质量门
- Codex 专用工具（pipeline skill、thread-router 等）耦合在业务仓库中，增加了维护成本

## 对其他项目的建议

1. 入职访谈时，花时间确认红线，越具体越好
2. 质量门要快（quick < 30s），否则没人跑
3. 文档要精（AGENTS.md 60-80 行足够），太长没人读
4. bugfix-log 是性价比最高的文档，坚持写
