---
name: structure-standard
description: 评估和生成前后端项目目录结构与代码规约。当用户要求搭建新项目、审查代码结构、评估架构质量、重构目录组织时使用此 skill。覆盖 Python/FastAPI/LangGraph 后端和 Vue 3/Vite 前端的标准化目录模板与 100 分评分体系。
---

# Codebase Structure Standard

用于评估和生成后端/前端项目的目录结构与代码规约。新项目搭建时直接套用模板；存量项目审查时逐项评分。

## 触发场景

- 用户说"搭建新项目"/"初始化项目结构"/"项目架构怎么做"
- 用户说"审查代码结构"/"评估架构"/"打分"
- 用户说"重构目录"/"整理模块"

## 后端目录模板（Python / FastAPI / LangGraph）

按以下结构生成新项目：

```
<service>/
├── pyproject.toml
├── .env.example
├── README.md
├── tests/
└── app/
    ├── __init__.py
    ├── main.py             # FastAPI 入口 + 中间件注册
    ├── core/
    │   ├── config.py       # Pydantic Settings，单一配置类
    │   ├── observability.py # structlog + trace_id + Langfuse/OTel
    │   ├── security.py     # 认证/授权/角色检查
    │   └── circuit_breaker.py
    ├── api/                # 路由层 — 薄层，只做依赖解析和委托
    ├── schemas/            # Pydantic v2 请求/响应/DTO
    ├── clients/            # 外部服务 HTTP 客户端
    ├── graphs/             # LangGraph 图 + 编排管道
    ├── rag/                # RAG 子系统（可选）
    └── tools/              # 业务工具注册与执行（可选）
```

## 前端目录模板（Vue 3 / Vite）

```
frontend/
├── package.json
├── vite.config.js
├── index.html
└── src/
    ├── main.js
    ├── App.vue
    ├── styles.css             # CSS 入口，@import 所有模块
    ├── api/                   # 集中式 fetch 客户端
    ├── styles/
    │   ├── tokens.css         # CSS 自定义属性
    │   ├── base.css           # 重置 + 全局
    │   ├── layout.css         # 外壳布局
    │   ├── components/        # UI 原子样式
    │   ├── features/          # 功能模块样式
    │   ├── animations.css
    │   ├── responsive.css
    │   └── composite.css
    ├── features/              # 功能模块
    │   └── <feature>/
    │       ├── components/
    │       └── composables/
    └── utils/
```

## 后端评分标准（100 分制）

逐项检查并给出分数：

| # | 维度 | 分值 | 通过标准 |
|---|------|------|----------|
| 1 | 目录分层 | 15 | core/api/schemas/clients/graphs 明确分离 |
| 2 | 端点薄层 | 15 | 端点方法 < 40 行，只做注入和委托 |
| 3 | 配置管理 | 10 | BaseSettings + 单例缓存 + .env.example |
| 4 | 代码复用 | 15 | 客户端抽象基类/Template Method，无重复 |
| 5 | 可观测性 | 10 | structlog + trace_id + 可选 Langfuse |
| 6 | 安全 | 10 | Depends 注入认证，角色与业务解耦 |
| 7 | 韧性 | 10 | 熔断器/重试/超时覆盖外部调用 |
| 8 | LangGraph | 10 | 条件边路由意图，同步图和异步管道分离 |
| 9 | 依赖整洁 | 5 | 无未使用依赖，uv.lock 锁定版本 |
| **合计** | | **100** | |

评分等级：**90+ 优秀 / 80+ 良好 / 70+ 合格 / <70 需重构**

## 前端评分标准（100 分制）

| # | 维度 | 分值 | 通过标准 |
|---|------|------|----------|
| 1 | 模块化 | 20 | feature 独立目录，components + composables |
| 2 | 状态管理 | 15 | use<Feature>Workspace 组合式函数封装状态 |
| 3 | CSS 分层 | 15 | tokens → base → layout → components → features |
| 4 | 组件职责 | 15 | 展示/容器分离；单文件 < 500 行 |
| 5 | API 层 | 10 | 集中式 HTTP 客户端，统一错误处理 |
| 6 | 路由 | 10 | 集中式导航配置，声明式视图切换 |
| 7 | 设计令牌 | 10 | CSS 自定义属性统一管理 |
| 8 | 样式命名 | 5 | 功能前缀命名（如 `news-card-title`） |
| **合计** | | **100** | |

评分等级同上。

## 通用红线

- 禁止硬编码密钥/连接字符串/内部 URL
- 禁止在路由函数中写业务逻辑或直接调 SDK
- 禁止同一逻辑块重复 ≥ 3 次未抽取
- 禁止提交 `.env` 到 Git
- 服务必须暴露 `GET /health`

## 输出格式

审查项目时，按以下格式输出：

```
## 架构评分

### 后端 (xx/100)
| # | 维度 | 得分 | 说明 |
|---|------|------|------|
| 1 | 目录分层 | x/15 | ... |
...

### 前端 (xx/100)
| # | 维度 | 得分 | 说明 |
|---|------|------|------|
| 1 | 模块化 | x/20 | ... |
...

### 改进项
1. [优先级] 问题描述 → 修复方案
2. ...
```
