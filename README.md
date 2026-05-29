# Structure Standard

> Claude Code skill：前后端项目目录结构规约与架构评分。一键审查或生成标准化项目骨架。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-skill-6b47ff)](https://claude.ai)

## 快速开始

```bash
git clone https://github.com/RichardWen924/Stucture-standard.skills.git
cp -r Stucture-standard.skills ~/.claude/skills/structure-standard
```

在 Claude Code 中使用：

```
/structure-standard 审查当前项目架构
/structure-standard 初始化一个新的 FastAPI 项目
```

## 评分总览

| 端 | 维度数 | 满分 | 等级线 |
|---|--------|------|--------|
| 后端 | 9 | 100 | 90 优秀 / 80 良好 / 70 合格 |
| 前端 | 8 | 100 | 90 优秀 / 80 良好 / 70 合格 |

## 后端 · 9 维评分

| # | 维度 | 分值 | 标准 |
|---|------|:----:|------|
| 1 | 目录分层 | 15 | `core/api/schemas/clients/graphs` 明确分离 |
| 2 | 端点薄层 | 15 | 路由方法 < 40 行，仅依赖注入 + 委托 |
| 3 | 配置管理 | 10 | Pydantic Settings 单例，`.env` 不进仓库 |
| 4 | 代码复用 | 15 | 抽象基类 / Template Method，无重复客户端 |
| 5 | 可观测性 | 10 | structlog JSON + trace_id + 可选 Langfuse |
| 6 | 安全 | 10 | `Depends` 注入认证，授权与业务解耦 |
| 7 | 韧性 | 10 | 熔断器 + 重试 + 超时覆盖所有外部调用 |
| 8 | 流程编排 | 10 | LangGraph 条件路由，同步图与异步管道分离 |
| 9 | 依赖整洁 | 5 | 零死依赖，`uv.lock` 版本锁定 |

## 前端 · 8 维评分

| # | 维度 | 分值 | 标准 |
|---|------|:----:|------|
| 1 | 模块化 | 20 | feature 独立目录，`components/` + `composables/` |
| 2 | 状态管理 | 15 | `use<Feature>Workspace` 组合式函数封装 |
| 3 | CSS 分层 | 15 | tokens → base → layout → components → features |
| 4 | 组件职责 | 15 | 展示/容器分离，单文件 < 500 行 |
| 5 | API 层 | 10 | 集中式 HTTP 客户端，统一错误处理 |
| 6 | 路由 | 10 | 集中式导航配置，声明式视图切换 |
| 7 | 设计令牌 | 10 | CSS 自定义属性统一色彩/间距/字体 |
| 8 | 样式命名 | 5 | 功能前缀命名（`news-card-title`） |

## 目录模板

### 后端

```
<service>/
├── pyproject.toml
├── .env.example
├── tests/                  # 镜像 app/ 结构
└── app/
    ├── main.py             # FastAPI 入口 + 中间件
    ├── core/               # config, security, observability, circuit_breaker
    ├── api/                # 薄路由，仅依赖解析与委托
    ├── schemas/            # Pydantic v2 请求/响应/DTO
    ├── clients/            # 外部服务 HTTP 客户端
    ├── graphs/             # LangGraph 编排管道
    ├── rag/                # RAG 子系统（可选）
    └── tools/              # 业务工具注册与执行（可选）
```

### 前端

```
frontend/
├── package.json
├── vite.config.js
└── src/
    ├── main.js             # createApp, < 10 行
    ├── App.vue             # 根组件，组件编排
    ├── api/                # 集中式 fetch + JWT 管理
    ├── styles/
    │   ├── tokens.css      # 设计令牌（CSS 变量）
    │   ├── base.css        # 重置 + 全局
    │   ├── layout.css      # 外壳布局
    │   ├── components/     # 按钮/卡片/对话框/表单等原子样式
    │   ├── features/       # 每模块样式
    │   ├── animations.css
    │   ├── responsive.css
    │   └── composite.css   # toast、开关等复合 UI
    ├── features/
    │   └── <name>/
    │       ├── components/     # 视图组件
    │       └── composables/    # 状态 + API 逻辑
    └── utils/
```

## 红线

- 禁止硬编码密钥、连接字符串、内部 URL
- 禁止在路由/组件中直调外部 SDK 或写业务逻辑
- 禁止同一逻辑块重复 ≥3 次未抽取
- 禁止 `.env` 提交到 Git
- 每个服务必须暴露 `GET /health`

## License

MIT
