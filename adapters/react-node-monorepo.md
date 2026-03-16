# 适配器：React + Node + TypeScript Monorepo

> 当项目使用 React 前端 + Node 后端 + TypeScript + Monorepo 结构时，参考本适配器补充项目约定。

## 推荐目录结构

```
project-root/
├── apps/
│   ├── web/          # 前端 SPA（React + Vite）
│   └── api/          # 后端 API（Express / Fastify）
├── packages/
│   └── shared/       # 共享 schema、类型、常量、i18n
├── docs/             # 里程碑、交接文档
├── tests/e2e/        # E2E 测试
├── AGENTS.md         # Agent 开发指南
└── README.md
```

## 分层约定

### 前端（apps/web）
- **路由层**：页面组件，轻量，只做导航和布局
- **查询层**：TanStack Query 或 SWR，管理服务端状态
- **状态层**：Zustand 或 Context，管理客户端状态
- **组件层**：可复用 UI 组件，不含业务逻辑

### 后端（apps/api）
- **路由层**：只做参数解析和权限检查，调用 Controller
- **Controller 层**：调用 Service，组装响应
- **Service 层**：业务逻辑，调用 DB 层
- **DB 层**：数据库查询，返回原始数据

### 共享层（packages/shared）
- Zod schema（前后端共用的数据结构定义）
- TypeScript 类型（从 schema 推导，不手写重复 interface）
- 常量和枚举
- i18n 翻译文件（如有）

## 关键约定

**共享包变更时**
修改 `packages/shared` 后，必须重新构建共享包或重启 dev server，否则前后端用的还是旧版本。

**API 设计**
- RESTful，路由命名用名词复数（`/users`、`/items`）
- 统一响应格式：`{ data, error, meta }`
- 错误码集中定义，不在 controller 硬编码错误消息

**数据库（如有 ORM）**
- 业务数据使用软删除（`deleted_at`），不物理删除
- 数据库变更通过 migration 管理，不手写 SQL
- 查询必须带必要的过滤条件（多租户场景必带 tenant_id）

**前端组件**
- 单文件不超过 200 行，超过则拆分
- loading / empty / error 三态完整实现
- 不在 JSX 中硬编码用户可见文案（走 i18n 或常量）

## 质量门建议

```json
{
  "scripts": {
    "check:quick": "pnpm lint && pnpm test",
    "check:precommit": "pnpm lint && pnpm build && pnpm test",
    "check:ship": "pnpm check:precommit && pnpm e2e"
  }
}
```

## 常见坑

- **monorepo 中的模块解析**：确保各包的 `tsconfig.json` 路径配置正确
- **共享包 ESM/CJS 兼容**：Node 和浏览器对模块格式要求不同，共享包需要正确配置 `exports`
- **环境变量管理**：前后端各自的 `.env` 文件，不要混用
- **端口冲突**：前端 dev server 和后端 API 要用不同端口，并配置代理
