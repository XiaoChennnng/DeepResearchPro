# DeepResearch Pro 项目架构

## 1. 整体架构图

```mermaid
graph TB
    User[用户]
    
    subgraph "前端层 (React + Vite)"
        Router[路由系统]
        Pages[页面组件]
        Dashboard[Dashboard页面]
        Process[ProcessView页面]
        Report[ReportView页面]
        History[History页面]
        Account[Account页面]
        Login[Login页面]
        Components[UI组件]
        API_Service[API服务]
        Stores[状态管理]
    end
    
    subgraph "桌面应用层 (可选 Tauri + Rust)"
        Tauri[Tauri 主进程]
        Rust_Code[Rust 代码]
    end
    
    subgraph "后端层 (FastAPI)"
        API_Router[API路由]
        Research_Endpoint[Research接口]
        WebSocket_Endpoint[WebSocket接口]
        Export_Endpoint[Export接口]
        Settings_Endpoint[Settings接口]
        Inverter_Endpoint[Inverter接口]
        Services[服务层]
        Research_Service[Research Service]
        Core[核心模块]
        Config[配置管理]
        LLM_Factory[LLM工厂]
        Cache_Manager[缓存管理]
        Embedding_Service[向量嵌入服务]
        Logging[日志系统]
        DB[数据库层]
        SQLAlchemy[SQLAlchemy ORM]
        SQLite[SQLite数据库]
        Models[数据模型]
    end
    
    subgraph "多智能体层 (Multi-Agent)"
        Orchestrator[上下文协调器]
        Context_Manager[上下文管理器]
        Knowledge_Graph[知识图谱]
        Workflows[工作流]
        Research_Workflow[ResearchWorkflow]
        LangGraph_Workflow[LangGraphWorkflow]
        Agents[智能体]
        Planner[Planner Agent]
        Searcher[Searcher Agent]
        Curator[Curator Agent]
        Analyzer[Analyzer Agent]
        Writer[Writer Agent]
        Citer[Citer Agent]
        Reviewer[Reviewer Agent]
    end
    
    subgraph "外部服务层"
        LLM_Providers[LLM提供商]
        OpenAI[OpenAI]
        DeepSeek[DeepSeek]
        Other_LLM[其他LLM]
        Search_Services[搜索服务]
        DuckDuckGo[DuckDuckGo]
        Tavily[Tavily 可选]
    end
    
    User -->|浏览器/桌面应用| Router
    Router --> Pages
    Pages --> Dashboard
    Pages --> Process
    Pages --> Report
    Pages --> History
    Pages --> Account
    Pages --> Login
    Pages --> Components
    Pages --> API_Service
    API_Service --> Stores
    API_Service -->|HTTP/WebSocket| API_Router
    
    Router -->|桌面应用| Tauri
    Tauri --> Rust_Code
    
    API_Router --> Research_Endpoint
    API_Router --> WebSocket_Endpoint
    API_Router --> Export_Endpoint
    API_Router --> Settings_Endpoint
    API_Router --> Inverter_Endpoint
    Research_Endpoint --> Services
    Services --> Research_Service
    Services --> Core
    Core --> Config
    Core --> LLM_Factory
    Core --> Cache_Manager
    Core --> Embedding_Service
    Core --> Logging
    Services --> DB
    DB --> SQLAlchemy
    SQLAlchemy --> SQLite
    DB --> Models
    
    Research_Service --> Orchestrator
    Orchestrator --> Context_Manager
    Orchestrator --> Knowledge_Graph
    Orchestrator --> Workflows
    Workflows --> Research_Workflow
    Workflows --> LangGraph_Workflow
    Workflows --> Agents
    Agents --> Planner
    Agents --> Searcher
    Agents --> Curator
    Agents --> Analyzer
    Agents --> Writer
    Agents --> Citer
    Agents --> Reviewer
    
    LLM_Factory -->|调用| LLM_Providers
    LLM_Providers --> OpenAI
    LLM_Providers --> DeepSeek
    LLM_Providers --> Other_LLM
    Searcher -->|搜索| Search_Services
    Search_Services --> DuckDuckGo
    Search_Services --> Tavily
```

## 2. Agent工作流图

```mermaid
flowchart LR
    Start((开始)) --> Planner[Planner\n规划研究任务]
    Planner --> Searcher[Searcher\n搜索信息]
    Searcher --> Curator[Curator\n筛选整理信息]
    Curator --> Analyzer[Analyzer\n深度分析]
    Analyzer --> Writer[Writer\n撰写报告]
    Writer --> Citer[Citer\n添加引用]
    Citer --> Reviewer[Reviewer\n质量审核]
    
    Reviewer -->|审核通过| Finish((完成))
    Reviewer -->|审核未通过<br>且未达最大重试| Writer
    
    style Planner fill:#e1f5ff
    style Searcher fill:#fff9e6
    style Curator fill:#ffe6f7
    style Analyzer fill:#e6ffe6
    style Writer fill:#fff0e6
    style Citer fill:#f0e6ff
    style Reviewer fill:#ffe6e6
```

## 3. 目录结构

```
DeepResearch Pro/
├── src/                     # 前端 (React + Vite + TypeScript)
│   ├── app/                 # 应用核心文件
│   │   ├── auth-provider.tsx
│   │   ├── main.tsx
│   │   ├── require-auth.tsx
│   │   ├── router.tsx
│   │   └── styles.css
│   ├── components/          # React组件
│   │   ├── layout/          # 布局组件
│   │   └── ui/              # UI组件
│   ├── pages/               # 页面组件
│   ├── services/            # API服务
│   ├── stores/              # 状态管理 (Zustand)
│   └── assets/              # 静态资源
├── src-tauri/               # Tauri桌面应用 (Rust)
│   ├── src/                 # Rust源代码
│   └── Cargo.toml
├── backend/                 # 后端 (FastAPI + Python)
│   ├── app/                 # 应用核心
│   │   ├── agents/          # 多智能体系统
│   │   │   ├── base.py      # Agent基类
│   │   │   ├── planner.py   # 规划Agent
│   │   │   ├── searcher.py  # 搜索Agent
│   │   │   ├── curator.py   # 筛选Agent
│   │   │   ├── analyzer.py  # 分析Agent
│   │   │   ├── writer.py    # 撰写Agent
│   │   │   ├── citer.py     # 引用Agent
│   │   │   ├── reviewer.py  # 审核Agent
│   │   │   └── workflow.py  # 工作流管理
│   │   ├── api/             # API路由
│   │   │   ├── endpoints/   # 端点实现
│   │   │   └── router.py
│   │   ├── core/            # 核心模块
│   │   │   ├── config.py    # 配置管理
│   │   │   ├── llm_factory.py # LLM工厂
│   │   │   ├── cache_manager.py # 缓存管理
│   │   │   └── logging.py   # 日志系统
│   │   ├── db/              # 数据库
│   │   │   ├── database.py  # 数据库连接
│   │   │   └── models.py    # 数据模型
│   │   ├── orchestrator/    # 协调器
│   │   │   ├── context_manager.py # 上下文管理
│   │   │   ├── context_orchestrator.py # 上下文协调
│   │   │   ├── knowledge_graph.py # 知识图谱
│   │   │   └── langgraph_workflow.py # LangGraph工作流
│   │   ├── services/        # 业务服务
│   │   │   └── research_service.py # 研究服务
│   │   └── schemas/         # Pydantic模型
│   ├── requirements.txt     # Python依赖
│   ├── run.py               # 启动脚本
│   └── test_*.py            # 测试文件
├── public/                  # 静态资源
├── index.html
├── vite.config.ts
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

## 4. 技术栈总结

### 前端
- React 19.1.0
- TypeScript
- Vite 7.0.4
- Tailwind CSS
- Radix UI
- React Router
- Zustand (状态管理)

### 后端
- FastAPI 0.115.6
- SQLAlchemy 2.0.36
- SQLite
- LangChain / LangGraph
- OpenAI SDK
- DuckDuckGo Search

### 桌面应用 (可选)
- Tauri 2.x
- Rust
