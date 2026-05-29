# Codebase Structure Standard

评估和生成前后端项目目录结构与代码规约的 Claude Code skill。新项目搭建时套用模板，存量项目审查时逐项评分。100 分制，覆盖 Python/FastAPI/LangGraph 后端和 Vue 3/Vite 前端。

## 安装

```bash
# 克隆仓库
git clone https://github.com/RichardWen924/structure-standard.git

# 注册为 Claude Code skill
cp -r structure-standard ~/.claude/skills/structure-standard
```

## 使用方法

在 Claude Code 中输入：

```
/structure-standard 审查当前项目的架构
```

或

```
/structure-standard 帮我初始化一个新的 FastAPI 项目
```

## 评分体系

### 后端（9 维度 × 100 分）

| 维度 | 分值 | 核心要求 |
|------|------|----------|
| 目录分层 | 15 | core/api/schemas/clients/graphs 分离 |
| 端点薄层 | 15 | 路由 < 40 行，只做注入委托 |
| 配置管理 | 10 | BaseSettings + 单例 + .env.example |
| 代码复用 | 15 | Template Method，无重复客户端 |
| 可观测性 | 10 | structlog + trace_id + Langfuse |
| 安全 | 10 | Depends 注入，角色与业务解耦 |
| 韧性 | 10 | 熔断器/重试/超时 |
| LangGraph | 10 | 条件路由，图与管道分离 |
| 依赖整洁 | 5 | 无死依赖 |

### 前端（8 维度 × 100 分）

| 维度 | 分值 | 核心要求 |
|------|------|----------|
| 模块化 | 20 | feature 独立目录 |
| 状态管理 | 15 | Composables 封装 |
| CSS 分层 | 15 | tokens → base → layout → features |
| 组件职责 | 15 | 单文件 < 500 行 |
| API 层 | 10 | 集中式客户端 |
| 路由 | 10 | 声明式配置 |
| 设计令牌 | 10 | CSS 变量统一 |
| 样式命名 | 5 | 功能前缀 |

**90+ 优秀 / 80+ 良好 / 70+ 合格 / <70 需重构**

## 目录模板

### 后端

```
<service>/
├── pyproject.toml
├── .env.example
├── tests/
└── app/
    ├── main.py
    ├── core/          # config, observability, security, circuit_breaker
    ├── api/           # 薄路由层
    ├── schemas/       # Pydantic v2 模型
    ├── clients/       # 外部 HTTP 客户端
    ├── graphs/        # LangGraph 编排
    ├── rag/           # RAG 子系统（可选）
    └── tools/         # 业务工具（可选）
```

### 前端

```
frontend/
├── package.json
├── vite.config.js
└── src/
    ├── main.js
    ├── App.vue
    ├── styles.css
    ├── api/           # 集中式 HTTP
    ├── styles/        # tokens → base → layout → components → features
    ├── features/      # <feature>/components + composables
    └── utils/
```

## License

MIT
