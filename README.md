<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-v16-dark.svg">
  <img alt="kris tan · 开源维护 · 知识图谱 SaaS / GraphRAG / Multi-Agent。主力项目 k-graph-saas（514 Stars，v1.6 交付），支持 Neo4j + Milvus 多租户图谱、1-8 跳可核验证据链、多租户并发压测与标准 MCP 工具生态。" src="assets/header-v16-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/KrisWuli006/k-graph-saas">主力项目：k-graph-saas</a> ·
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md">十分钟证据链对照</a> ·
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md">DSH 插件与标准 MCP</a> ·
  <a href="https://github.com/KrisWuli006/django-vue3-admin">企业级中后台：django-vue3-admin</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-v16-dark.svg">
  <img alt="自动化验证闭环 5,000+ 项通过，12 租户图谱并发压测 445 ops/s 且 0 泄漏，DSH 与标准 MCP 共享 13 工具，k-graph-saas 获 514 Stars。" src="assets/kpi-v16-light.svg" width="100%">
</picture>

## 核心公开工程

| 项目 | 技术栈与架构 | 当前状态与工程摘要 |
| --- | --- | --- |
| [**k&#8209;graph&#8209;saas**](https://github.com/KrisWuli006/k-graph-saas) | `Python 3.12+` + `Vue 3` + `Neo4j` + `Milvus` + `PostgreSQL` + `Docker Compose`（Container / Cube 沙盒） | **主力维护（514 ★ / 35 Forks · MIT）**：多租户知识图谱与多智能体 SaaS；覆盖 **1–8 跳**证据链与原文行号溯源、GraphRAG / LightRAG / Graphiti / Cognee 四范式图谱分析、全网订阅时间轴与 3D 情报大屏；新增多租户图谱并发压测（12 租户实测 **445.41 ops/s**、P95 **52.75 ms**、**0** 隔离违规）与播放期实时图刷新前端回归（全量 **1,079** 前端单测 + **71** 性能单测通过） |
| [**@k&#8209;graph&#8209;saas/dsh&#8209;plugin &amp; MCP**](https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md) | `TypeScript` + DeepSeek Harness 插件 + 零依赖标准 MCP stdio Server（`k-graph-saas-mcp`）+ `/api/kgraph` BFF 代理 | **已发布并实测（17/17 通过）**：共享同一份 **13 个**原生 Agent 工具（子图、1–8 跳最短路径、双层检索、冲突雷达与专题研究）；同时支持嵌入 DeepSeek Harness Web/Desktop 与通过标准 MCP（JSON-RPC 2.0 stdio）直连 **Agno / OpenClaw / Hermes-Agent / Pi / Claude Code / Cursor**，本地 `0600` 凭据隔离且支持环境变量实例覆盖 |
| [**django&#8209;vue3&#8209;admin**](https://github.com/KrisWuli006/django-vue3-admin) | `Django 4.2` + `DRF` + `JWT` + `Casbin RBAC` + `Celery` + `Channels` + `Vue 3 / Vite 3 / Pinia` | **开源中后台模板（5 ★ · MulanPSL-2.0）**：企业级前后端分离权限骨架，内置多维度数据权限、动态路由/菜单/按钮鉴权、操作日志、定时任务与服务监控，支持 Docker Compose 一键编排 |

## 四个代表性工程实践

1. **可复算多跳证据链与零幻觉拒答**：针对传统切块文本检索在默认上下文预算下难以贯通跨文档依赖链的问题，在 `k-graph-saas` 中落地 **1–8 跳**有向最短路径、逆向查找不翻转原边方向、来源文档行号定位与离线可交互 HTML / Markdown 证据导出；配套零依赖 `evidence-walk` 三题对照，默认 Top-3 文本检索无法贯通客户影响链，而图谱沿 `01-service.md#L4 → 02-handoff.md#L3 → 03-customers.md#L3` 完整闭环，并在缺失关键边时显式拒答。[三题复算说明](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md) · [逐跳核对结果](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/results.md)
2. **多租户图谱并发压测与跨租户隔离校验**：接入统一性能入口 `python -m backend.test.performance graph`（[`2093d4f`](https://github.com/KrisWuli006/k-graph-saas/commit/2093d4f)），`offline` 模式并发压测真实 GraphRAG 洞察、LightRAG 双层 RRF 检索与 Graphiti 演化冲突算法（12 租户 × 60 节点 × 5 轮实测 **445.41 ops/s**、P50 **16.40 ms**、P95 **52.75 ms**、**0** 外租户 ID/名称泄漏），`live` 模式核对三端点 JSON 契约并执行全端点跨租户拒绝探测；配套跨租户名称泄漏注入、删边失效与 HTML 200 / 500 负向测试。[架构决策记录](https://github.com/KrisWuli006/k-graph-saas/blob/main/docs/develop-guides/decisions/implemented/2026-12-20-graph-bench-playback-mcp.md)
3. **时间轴实时图刷新回归与显式 Schema 演进**：在专题研究与全网订阅监控（`knowledge schema v3 → v4`）基础上，补齐 `GraphHistory` 与 `KnowledgeGraphSection` 的自动化组件回归测试（[`graphHistoryPlayback.test.js`](https://github.com/KrisWuli006/k-graph-saas/blob/main/frontend/test/unit/graphHistoryPlayback.test.js)），证明 5000ms 构图状态轮询收尾与实时图刷新期间时间轴不关闭、自动回放不中断，而切库、筛选、切后台、手动 seek 与令牌变更会同步中止在途请求并丢弃晚到结果。
4. **DSH 原生融合与零依赖标准 MCP 生态适配**：同一套 `@k-graph-saas/dsh-plugin` 除提供 DeepSeek Harness 双视图 UI 与受鉴权 `/api/kgraph` BFF 代理外，同步构建标准 MCP stdio Server `lib/mcp.js`（bin：`k-graph-saas-mcp`），零外部运行时依赖复用 13 个图谱工具；支持 `realpathSync` 软链执行、显式环境变量优先于磁盘配置、队列异常 `-32603` 隔离恢复与 Bearer / `yxkey_` 凭据脱敏，一键接入 Agno、OpenClaw、Hermes-Agent、Pi、Claude Code 与 Cursor。

## 工程路线与交付边界

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-v16-dark.svg">
  <img alt="k-graph-saas 已完成 v1.0 至 v1.6 全部七个阶段工程交付，包含多租户并发压测、实时图刷新前端回归与标准 MCP 多智能体生态适配。" src="assets/roadmap-v16-light.svg" width="100%">
</picture>

- **已交付（v1.0 – v1.6，7/7 收官）**：多租户知识图谱 SaaS 底座、1–8 跳可核验证据链与离线交互报告、专题研究工作台与 3D 演化大屏、GraphRAG / LightRAG / Graphiti / Cognee 四范式洞察、`@k-graph-saas/dsh-plugin` 原生融合与 `k-graph-saas-mcp` 标准 MCP 生态适配、多租户图谱并发压测（`445.41 ops/s`，`0` 泄漏），以及播放期实时图刷新前端自动化回归。
- **按需手工探针边界（需外部硬件/密钥）**：Linux/KVM `Cube` 强隔离硬件探针（`cube-hosted-probe.yml`）、付费外部模型供应商在线探针（`real-provider-probe.yml`）与运行中 Compose 拓扑的 `graph --mode live` 在线压测，按仓库测试规范作为独立手工工作流执行。

## 技术栈与验证边界

- **后端与数据底座**：Python 3.12 / 3.13、FastAPI、Django 4.2、Neo4j、Milvus、PostgreSQL、Redis、MinIO、Celery、Docker Compose（Container / Cube 沙盒）。
- **前端与 Agent 生态**：Vue 3、TypeScript、Vite、Element Plus、Pinia、3D 实体图谱可视化、DeepSeek Harness (`dsh`)、标准 MCP (JSON-RPC 2.0 stdio)、Skills 与外部 Agent 生态（Agno / OpenClaw / Hermes-Agent / Pi）。
- **验证方法**：后端单测基线 3,855+ 与性能压测单测（71 passed）+ 前端单测（1,079 passed）+ DSH/MCP 插件单测与软链子进程测试（17 passed）+ 工程信任契约（369 decisions / 60 passed）+ VitePress 文档构建 + 离线可复算 `evidence-walk`（5 passed）与独立 Reviewer 审查。
