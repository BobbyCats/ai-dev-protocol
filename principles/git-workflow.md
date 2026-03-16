# Git 工作流原则

## 分支策略

```
main        ← 生产分支，仅通过 PR/merge 合入，不直接推送
develop     ← 开发主分支
feature/*   ← 功能分支，完成后合入 develop
fix/*       ← 修复分支，完成后合入 develop
```

分支命名建议：`feature/user-auth`、`fix/login-redirect`，简短描述功能/问题。

## 提交信息

格式：`<type>: <简短描述>`（推荐 Conventional Commits）

| type | 用途 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档变更 |
| `refactor` | 重构（无功能变化） |
| `test` | 测试相关 |
| `chore` | 构建/工具/依赖等 |

示例：
- `feat: 实现用户登录功能`
- `fix: 修复配方成本计算循环引用`
- `docs: 更新 README 启动说明`

## 提交粒度

- 每次提交做一件事，可还原，可理解
- 不把无关修改混入同一提交
- 不提交 .env / 密钥 / node_modules / 编译产物

## .gitignore 必须包含

```
.env
.env.*
node_modules/
dist/
build/
*.log
.DS_Store
```

## 禁止操作

- 不 force push 到 main / develop
- 不提交敏感信息（密钥、凭证、个人数据）
- 不 rebase 已推送到远程的公共分支
