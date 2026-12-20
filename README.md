<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg?v=2">
  <img alt="kris tan · 开源维护 · 知识图谱 SaaS / GraphRAG / Multi-Agent。主力项目 k-graph-saas（514 Stars），支持 Neo4j + Milvus 多租户图谱、1-8 跳可核验证据链与 DeepSeek Harness 原生融合插件。" src="assets/header-light.svg?v=2" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/KrisWuli006/k-graph-saas">主力项目：k-graph-saas</a> ·
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md">十分钟证据链对照</a> ·
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md">DeepSeek Harness 插件</a> ·
  <a href="https://github.com/KrisWuli006/django-vue3-admin">企业级中后台：django-vue3-admin</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-dark.svg">
  <img alt="自动化验证闭环 4,991 项通过，图谱证据链支持 1-8 跳原文定位，DeepSeek Harness 原生融合插件提供 13 个 Host 工具，k-graph-saas 获 514 Stars。" src="assets/kpi-light.svg" width="100%">
</picture>

## 核心公开工程

| 项目 | 技术栈与架构 | 当前状态与工程摘要 |
| --- | --- | --- |
| [**k&#8209;graph&#8209;saas**](https://github.com/KrisWuli006/k-graph-saas) | `Python 3.12+` + `Vue 3` + `Neo4j` + `Milvus` + `PostgreSQL` + `Docker Compose`（Container / Cube 沙盒） | **主力维护（514 ★ / 35 Forks · MIT）**：多租户知识图谱与多智能体 SaaS；覆盖 **1–8 跳**证据链与原文行号溯源、GraphRAG / LightRAG / Graphiti / Cognee 四范式图谱分析、全网订阅时间轴与 3D 情报大屏；**4,991 项**自动化验证通过（后端 **3,855** + 前端 **1,076** + 真实 PG/HTTP 集成 **23** + 迁移 **37**） |
| [**@k&#8209;graph&#8209;saas/dsh&#8209;plugin**](https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md) | `TypeScript` + DeepSeek Harness Host/Client 插件 + 受鉴权 `/api/kgraph` BFF 代理 | **已发布并集成**：注册 **13 个**原生 Agent 工具（知识库检索、Neo4j 子图、1–8 跳最短路径、双层融合检索与冲突雷达）；本地 `$DSH_HOME/k-graph-saas.json`（`0600`）隔离凭据，浏览器零明文密钥；提供 Web/Desktop 左侧全画布与会话右侧停靠双视图 |
| [**django&#8209;vue3&#8209;admin**](https://github.com/KrisWuli006/django-vue3-admin) | `Django 4.2` + `DRF` + `JWT` + `Casbin RBAC` + `Celery` + `Channels` + `Vue 3 / Vite 3 / Pinia` | **开源中后台模板（5 ★ · MulanPSL-2.0）**：企业级前后端分离权限骨架，内置多维度数据权限、动态路由/菜单/按钮鉴权、操作日志、定时任务与服务监控，支持 Docker Compose 一键编排 |

## 四个代表性工程实践

1. **可复算多跳证据链与零幻觉拒答**：针对传统切块文本检索在默认上下文预算下难以贯通跨文档依赖链的问题，在 `k-graph-saas` 中落地 **1–8 跳**有向最短路径、逆向查找不翻转原边方向、来源文档行号定位与离线可交互 HTML / Markdown 证据导出；配套零依赖 `evidence-walk` 三题对照，默认 Top-3 文本检索无法贯通客户影响链，而图谱沿 `01-service.md#L4 → 02-handoff.md#L3 → 03-customers.md#L3` 完整闭环，并在缺失关键边时显式拒答。[三题复算说明](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md) · [逐跳核对结果](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/results.md)
2. **四范式图谱引擎与跨库实体隔离**：在同一套 `Neo4j + Milvus` 底座上融合确定性标签传播社区发现与 PageRank 枢纽/跨社区桥梁（`/api/graph/insights`）、Local+Global RRF 双层融合检索（`/api/graph/dual-retrieve`）、`0–100` 图谱健康体检，以及跨历史帧的事实变更/目标漂移冲突雷达（`/api/knowledge/research/{kb_id}/evolution`）；跨库探索（最多 4 库联查）按库严格隔离同名实体，避免跨租户误合并。
3. **研究工作台一致性审查与显式 Schema 迁移**：在全网专题研究、不可变快照时间轴与 RSS/Atom/GitHub Releases 订阅（`knowledge schema v3 → v4`）演进中，闭环并发与存储边界缺陷：三研究员+主编汇总前复核账号锁定、权限与材料版本；上传/发布异常按持久指针回读回收 MinIO 孤儿对象；建库与搜索前执行无网络供应商预校验并透传 `422` 业务提示；旧库升级走维护窗口显式迁移，启动绝不静默篡改数据。
4. **DeepSeek Harness 融合插件与 BFF 零明文凭据架构**：通过 `packages/dsh-plugin` 将远程多租户知识图谱后端无缝嵌入 `dsh` Web/Desktop 外壳；Host 侧暴露 **13 个**工具并在 `ctx.webServer` 挂载白名单鉴权代理 `/api/kgraph`，凭据仅落地于 `0600` 权限本地配置文件，前端界面全程不接触明文密钥，并支持一键将路径证据或实体追问流转到新会话。

## 工程路线与下一阶段

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-dark.svg">
  <img alt="k-graph-saas 已完成 v1.0 至 v1.5 六个阶段工程交付，下一阶段推进 KVM 沙盒压测、在线基准验证与多 Agent 协作生态。" src="assets/roadmap-light.svg" width="100%">
</picture>

- **已交付（v1.0 – v1.5）**：多租户知识图谱 SaaS 底座、1–8 跳可核验证据链与离线交互报告、专题研究工作台与 3D 演化大屏、GraphRAG / LightRAG / Graphiti / Cognee 四范式洞察、`@k-graph-saas/dsh-plugin` 原生融合插件，以及 4,991 项自动化验证闭环。
- **下一阶段（进行中）**：① 推进 Linux/KVM `Cube` 强隔离沙盒与多租户并发压测；② 补齐真实外部模型/检索供应商端到端基准与实时图刷新前端回归测试；③ 持续跟进并融合开源多智能体生态（`agno`、`openclaw`、`hermes-agent`、`pi`、`SQLBot`）。

## 技术栈与验证边界

- **后端与数据底座**：Python 3.12 / 3.13、FastAPI、Django 4.2、Neo4j、Milvus、PostgreSQL、Redis、MinIO、Celery、Docker Compose（Container / Cube 沙盒）。
- **前端与 Agent 生态**：Vue 3、TypeScript、Vite、Element Plus、Pinia、3D 实体图谱可视化、DeepSeek Harness (`dsh`)、Skills 与 MCP 协议。
- **验证方法**：后端 pytest（3,855 passed）+ 前端单测（1,076 passed）+ 真实 PostgreSQL/HTTP 集成（23 passed）+ 显式迁移测试（37 passed）+ 368 项工程信任契约检查 + 离线可复算 `evidence-walk` 与截图对比盲评工具。
