# 适配器：Python + FastAPI

> 当项目使用 Python + FastAPI 作为后端时，参考本适配器补充项目约定。

## 推荐目录结构

```
project-root/
├── app/
│   ├── api/          # 路由层（routers）
│   ├── services/     # 业务逻辑层
│   ├── models/       # 数据模型（ORM）
│   ├── schemas/      # Pydantic schema（请求/响应验证）
│   ├── core/         # 配置、安全、依赖注入
│   └── db/           # 数据库连接和 migration
├── tests/            # 单元测试和集成测试
├── docs/             # 里程碑、交接文档
├── AGENTS.md
├── README.md
├── pyproject.toml    # 依赖管理（推荐 uv 或 poetry）
└── .env.example
```

## 分层约定

- **Router 层**：路由声明 + 参数验证，调用 Service
- **Service 层**：业务逻辑，调用 Repository 或直接调用 DB
- **Schema 层**：Pydantic model，用于请求验证和响应序列化
- **Model 层**：SQLAlchemy 或其他 ORM 的表定义

## 关键约定

**依赖管理**
- 推荐使用 `uv` 或 `poetry`，锁定依赖版本
- 区分 `dependencies` 和 `dev-dependencies`

**类型注解**
- 所有函数必须有类型注解
- 使用 Pydantic v2 进行数据验证

**数据库**
- 使用 Alembic 管理 migration
- 业务数据软删除（`deleted_at`）
- 使用 async SQLAlchemy（配合 FastAPI 的异步特性）

**错误处理**
- 统一使用 FastAPI 的 exception handler
- 错误响应格式：`{ "error": { "code": "...", "message": "..." } }`

## 质量门建议

```toml
[tool.taskipy.tasks]
check-quick = "ruff check . && pytest tests/unit"
check-precommit = "ruff check . && mypy . && pytest"
check-ship = "task check-precommit"
```

## 常见坑

- **异步陷阱**：混用 sync/async 会导致事件循环阻塞
- **Pydantic v1 vs v2**：API 差异较大，确认版本后再写代码
- **CORS 配置**：前后端分离时需要正确配置 CORS 中间件
