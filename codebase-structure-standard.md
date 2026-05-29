# Codebase Structure Standard

评估后端/前端项目目录结构与代码规约的评分标准。适用于新项目搭建和存量项目审查。

---

## 一、后端结构规约（Python / FastAPI / LangGraph）

### 1.1 目录结构

```
<service>/
├── pyproject.toml          # 依赖与项目元数据
├── .env / .env.example     # 环境配置
├── README.md
├── tests/                  # 所有测试，镜像 app/ 结构
└── app/
    ├── __init__.py
    ├── main.py             # FastAPI 入口 + 中间件注册
    ├── core/               # 横切关注点
    │   ├── config.py       # Pydantic Settings，单一配置类
    │   ├── observability.py # 日志 + 追踪 + Langfuse
    │   ├── security.py     # 认证/授权/角色检查
    │   └── circuit_breaker.py
    ├── api/                # 路由层 — 薄层，只做依赖解析和委托
    │   ├── chat.py
    │   ├── rag.py
    │   └── tools.py
    ├── schemas/            # Pydantic v2 模型 — 请求/响应/DTO
    │   ├── chat.py
    │   └── rag.py
    ├── clients/            # 外部服务 HTTP 客户端
    │   ├── llm.py
    │   └── business_api.py
    ├── graphs/             # LangGraph 图 + 编排管道
    │   ├── basic_chat_graph.py
    │   └── tool_execution.py
    ├── rag/                # RAG 子系统
    │   ├── service.py
    │   ├── embedding.py
    │   └── text_splitter.py
    └── tools/              # 业务工具注册与执行
        ├── registry.py
        └── daily_summary.py
```

### 1.2 评分标准

| 维度 | 分值 | 通过标准 | 扣分项 |
|------|------|----------|--------|
| **目录分层** | 15 | core/api/schemas/clients/graphs 明确分离 | 所有代码堆在单文件；api 目录不存在 |
| **端点薄层** | 15 | 端点方法 < 40 行，只做依赖注入和委托 | 端点在路由函数中写业务逻辑或直接调 SDK |
| **配置管理** | 10 | 使用 `BaseSettings`，单例缓存，`.env` 不提交 | 硬编码密钥；配置散落各处；`.env` 进仓库 |
| **代码复用** | 15 | LLM/客户端用抽象基类或 Template Method，无重复 | 两个客户端类有 > 60% 的重复代码块 |
| **可观测性** | 10 | structlog JSON + trace_id 传播 + 可选 Langfuse/OTel | 只有 `print()` 或 `logging.info()`；无 trace 概念 |
| **安全** | 10 | 认证/授权通过 Depends 注入，角色校验与业务逻辑解耦 | API 密钥硬编码；授权逻辑写在业务代码里 |
| **韧性** | 10 | 外部调用有熔断器/重试/超时 | 裸调外部 API 无超时无重试 |
| **LangGraph** | 10 | 图用条件边路由意图，同步图与异步管道分离 | 线性图无分支；图不返回值/不参与管道 |
| **依赖整洁** | 5 | 无未使用的依赖；依赖版本锁定 | `pyproject.toml` 中有未引用的包 |

**总分 100，90+ 优秀，80+ 良好，70+ 合格，<70 需重构。**

---

## 二、前端结构规约（Vue 3 / Vite）

### 2.1 目录结构

```
frontend/
├── package.json
├── vite.config.js
├── index.html
├── public/
└── src/
    ├── main.js
    ├── App.vue
    ├── styles.css             # CSS 入口，@import 所有模块
    ├── api/                   # HTTP 客户端 + 请求构建
    │   ├── clientApi.js       # 集中式 fetch 客户端
    │   └── agentChatPayload.js
    ├── styles/                # 分层 CSS
    │   ├── tokens.css         # CSS 自定义属性（设计令牌）
    │   ├── base.css           # 重置 + 全局元素
    │   ├── layout.css         # 应用外壳布局
    │   ├── components/        # 可复用 UI 原子样式
    │   │   ├── buttons.css
    │   │   ├── cards.css
    │   │   ├── dialogs.css
    │   │   └── forms.css
    │   ├── features/          # 每功能模块样式
    │   │   ├── news.css
    │   │   └── assistant.css
    │   ├── animations.css
    │   ├── responsive.css
    │   └── composite.css      # 复合 UI（toast、开关等）
    ├── features/              # 功能模块
    │   ├── news/
    │   │   ├── components/
    │   │   │   ├── NewsHomePanel.vue
    │   │   │   └── NewsDetailDialog.vue
    │   │   └── composables/
    │   │       └── useNewsWorkspace.js
    │   ├── assistant/
    │   │   ├── components/
    │   │   └── composables/
    │   └── shell/
    │       ├── components/
    │       ├── composables/
    │       └── config/
    └── utils/
```

### 2.2 评分标准

| 维度 | 分值 | 通过标准 | 扣分项 |
|------|------|----------|--------|
| **模块化** | 20 | 每个 feature 独立目录，components + composables 分离 | 所有组件放 `/components` 扁平目录 |
| **状态管理** | 15 | 组合式函数 `use<Feature>Workspace` 封装状态 + API 调用 | 组件内直接调 API；状态散落在模板中 |
| **CSS 分层** | 15 | tokens → base → layout → components → features → composite | 所有样式在单个文件；`scoped` 样式和全局样式混用 |
| **组件职责** | 15 | 展示组件与容器组件分离；对话框/面板为独立组件 | 单文件 > 500 行；同一文件内混合展示 + 数据获取 + 对话框 |
| **API 层** | 10 | 集中式 HTTP 客户端，统一错误处理 + JWT 管理 | 每个组件内直接 `fetch()`；URL 字符串散落 |
| **路由** | 10 | 集中式导航配置，声明式视图切换 | 硬编码 `v-if` 链超过 10 个分支；路由状态与 UI 耦合 |
| **设计令牌** | 10 | CSS 自定义属性统一管理颜色/间距/字体 | 色值硬编码在"组件内；无命名约定 |
| **样式命名** | 5 | BEM 或功能前缀命名（如 `news-card-title`），可读性好 | 无意义类名；滥用 `!important` |

**总分 100，90+ 优秀，80+ 良好，70+ 合格，<70 需重构。**

---

## 三、通用规约

### 3.1 必须

- **配置与代码分离**：密钥、端点 URL 通过环境变量或配置中心注入，不进仓库
- **健康检查**：每个服务暴露 `GET /health` 端点
- **测试镜像导出**：`tests/` 目录结构与源目录一一对应
- **依赖声明**：后端用 `pyproject.toml`，前端用 `package.json`，无幽灵依赖
- **入口文件简洁**：入口文件 < 20 行，只做初始化和启动

### 3.2 禁止

- 硬编码 API 密钥/连接字符串/内部 URL
- 在路由/组件函数中写 SQL 或直接调外部 SDK
- 同一逻辑块重复出现 ≥ 3 次未抽取
- 提交 `.env` 文件到 Git
- CSS 中使用绝对像素值做响应式布局
