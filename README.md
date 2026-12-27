<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-v2-dark.svg">
  <img alt="kris tan · 开源维护 · 知识图谱 SaaS / GraphRAG / Multi-Agent。主力项目 k-graph-saas（v1.6 交付），支持 Neo4j + Milvus 多租户图谱、1-8 跳可核验证据链、多租户并发压测与标准 MCP 工具生态。" src="assets/header-v2-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://github.com/KrisWuli006/k-graph-saas"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-repo-v2-dark.svg"><img src="assets/nav-repo-v2-light.svg" height="30" alt="主力项目 · k-graph-saas"></picture></a>&nbsp;
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-evidence-v2-dark.svg"><img src="assets/nav-evidence-v2-light.svg" height="30" alt="十分钟证据链对照"></picture></a>&nbsp;
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-mcp-v2-dark.svg"><img src="assets/nav-mcp-v2-light.svg" height="30" alt="DSH 插件与标准 MCP"></picture></a>&nbsp;
  <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/docs/develop-guides/decisions/implemented/2026-12-20-graph-bench-playback-mcp.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/nav-bench-v2-dark.svg"><img src="assets/nav-bench-v2-light.svg" height="30" alt="v1.6 压测与架构决策"></picture></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-v2-dark.svg">
  <img alt="自动化验证闭环 5,000+ 项通过，12 租户图谱并发压测 445 ops/s 且 0 泄漏，DSH 与标准 MCP 共享 13 工具，k-graph-saas 星标快照，最新星数见下方各仓库徽章。" src="assets/kpi-v2-light.svg" width="100%">
</picture>

## 核心公开工程

**[知识图谱 SaaS](https://github.com/KrisWuli006/k-graph-saas)** [![k-graph-saas Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/k-graph-saas/stargazers) &nbsp; · &nbsp; **[亚马逊选品 Skill](https://github.com/KrisWuli006/amazon-product-research-skill)** [![amazon-product-research-skill Stars](https://img.shields.io/github/stars/KrisWuli006/amazon-product-research-skill?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/amazon-product-research-skill/stargazers) &nbsp; · &nbsp; **[电商主图 Skill](https://github.com/KrisWuli006/ecommerce-product-image-skill)** [![ecommerce-product-image-skill Stars](https://img.shields.io/github/stars/KrisWuli006/ecommerce-product-image-skill?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/ecommerce-product-image-skill/stargazers)

<p align="center">
  <a href="https://github.com/KrisWuli006/k-graph-saas"><img width="99%" src="assets/k-graph.svg" alt="知识图谱与多智能体 SaaS · k-graph-saas"></a>
</p>

### 新项目 · 电商 Skills

<p align="center">
  <a href="https://github.com/KrisWuli006/amazon-product-research-skill"><img width="49%" src="assets/research.svg" alt="亚马逊选品与竞品分析 · amazon-product-research-skill"></a>
  <a href="https://github.com/KrisWuli006/ecommerce-product-image-skill"><img width="49%" src="assets/images.svg" alt="电商主图与详情页 · ecommerce-product-image-skill"></a>
</p>

| 项目 | 技术栈与架构 | 当前状态与工程摘要 |
| --- | --- | --- |
| [**k&#8209;graph&#8209;saas**](https://github.com/KrisWuli006/k-graph-saas)<br>[![k-graph-saas Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/k-graph-saas/stargazers) [![k-graph-saas Forks](https://img.shields.io/github/forks/KrisWuli006/k-graph-saas?style=flat&label=Forks&color=2563a6&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/k-graph-saas/forks) | `Python 3.12+` · `FastAPI` · `Vue 3` · `Neo4j` · `Milvus` · `PostgreSQL` · `Docker Compose`（Container / Cube 沙盒） | **主力维护（MIT）**：多租户知识图谱与多智能体 SaaS；覆盖 **1–8 跳**证据链与原文行号溯源、GraphRAG / LightRAG / Graphiti / Cognee 四范式图谱分析、全网订阅时间轴与 3D 情报大屏；已完成多租户并发压测（12 租户实测 **445.41 ops/s**、P95 **52.75 ms**、**0** 隔离泄漏）与播放期实时图刷新前端回归（全量 **1,079** 前端单测 + **71** 性能单测通过） |
| [**@k&#8209;graph&#8209;saas/dsh&#8209;plugin &amp; MCP**](https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md) | `TypeScript` · DeepSeek Harness 插件 · 零依赖标准 MCP stdio Server（`k-graph-saas-mcp`）· `/api/kgraph` BFF 代理 | **已发布并实测（17 / 17 通过）**：共享同一份 **13 个**原生 Agent 工具（子图、1–8 跳最短路径、双层融合检索、冲突雷达与专题研究）；同时支持嵌入 DeepSeek Harness Web/Desktop 与通过标准 MCP（JSON-RPC 2.0 stdio）直连 **Agno / OpenClaw / Hermes-Agent / Pi / Claude Code / Cursor**，本地 `0600` 凭据隔离并支持环境变量覆盖 |
| [**amazon-product-research-skill**](https://github.com/KrisWuli006/amazon-product-research-skill)<br>[![amazon-product-research-skill Stars](https://img.shields.io/github/stars/KrisWuli006/amazon-product-research-skill?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/amazon-product-research-skill/stargazers) | `Codex Skill` · `Python 3.9+` · `JSON` · `Markdown` | **亚马逊选品与竞品分析**：对比 ASIN、竞品 Listing、搜索词和买家评论，离线计算品牌集中度与评论提及率。用随行杯的模拟数据演示如何判断是否值得改模。[样本数据](https://github.com/KrisWuli006/amazon-product-research-skill/blob/main/cup-sample.json) · [选品报告](https://github.com/KrisWuli006/amazon-product-research-skill/blob/main/report.md) |
| [**ecommerce-product-image-skill**](https://github.com/KrisWuli006/ecommerce-product-image-skill)<br>[![ecommerce-product-image-skill Stars](https://img.shields.io/github/stars/KrisWuli006/ecommerce-product-image-skill?style=flat&label=Stars&color=fbbf24&labelColor=253448&cacheSeconds=300)](https://github.com/KrisWuli006/ecommerce-product-image-skill/stargazers) | `Codex Skill` · `Python 3.9+` · `JSON` · `Markdown` | **电商主图与详情页**：根据商品参考图和已核实的卖点，规划主图、场景图与详情页分镜。离线脚本输出逐图提示词，仓库附 **9 张随行杯案例图**。[分镜示例](https://github.com/KrisWuli006/ecommerce-product-image-skill/blob/main/references/example.json) · [查看套图](https://github.com/KrisWuli006/ecommerce-product-image-skill) |

## 系统架构与并发压测实测

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arch-v2-dark.svg">
  <img alt="k-graph-saas 四层系统架构与 12 租户图谱并发压测实测分布：P50 16.40 ms、P95 52.75 ms、P99 71.23 ms、445.4 ops/s、0/180 泄漏。" src="assets/arch-v2-light.svg" width="100%">
</picture>

## 四个代表性工程实践

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>1. 可复算多跳证据链与零幻觉拒答</strong><br><br>
      落地 <strong>1–8 跳</strong>有向最短路径、逆向查找不翻转原边方向、来源文档行号定位与离线可交互 HTML / Markdown 证据导出；零依赖 <code>evidence-walk</code> 三题对照中，图谱沿 <code>01#L4 → 02#L3 → 03#L3</code> 贯通客户影响链，并在缺边时显式拒答。<br><br>
      <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md">三题复算说明</a> · <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/results.md">逐跳核对结果</a>
    </td>
    <td width="50%" valign="top">
      <strong>2. 多租户并发压测与跨租户隔离校验</strong><br><br>
      接入统一性能入口 <code>python -m backend.test.performance graph</code>（<a href="https://github.com/KrisWuli006/k-graph-saas/commit/2093d4f"><code>2093d4f</code></a>），<code>offline</code> 并发实测 <strong>445.41 ops/s</strong>、P95 <strong>52.75 ms</strong>、<strong>0</strong> 外租户 ID/名称泄漏；<code>live</code> 模式核对三端点 JSON 契约并执行全端点跨租户拒绝探测。<br><br>
      <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/docs/develop-guides/decisions/implemented/2026-12-20-graph-bench-playback-mcp.md">架构决策记录</a> · <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/backend/test/performance/graph_bench.py">压测源码</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>3. 时间轴实时图刷新回归与 Schema 演进</strong><br><br>
      在专题研究与全网订阅监控（<code>schema v3 → v4</code>）基础上，补齐 <code>GraphHistory</code> 与 <code>KnowledgeGraphSection</code> 真实组件回归，验证 <code>5000ms</code> 构图轮询刷新期间时间轴不关闭、回放不中断，而切库、切后台、手动 seek 与令牌变更会中止在途请求。<br><br>
      <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/frontend/test/unit/graphHistoryPlayback.test.js">前端回归测试</a>
    </td>
    <td width="50%" valign="top">
      <strong>4. DSH 原生融合与零依赖标准 MCP 生态</strong><br><br>
      同一套 <code>@k-graph-saas/dsh-plugin</code> 除提供双视图 UI 与受鉴权 <code>/api/kgraph</code> BFF 代理外，同步构建标准 MCP Server <code>lib/mcp.js</code>（<code>k-graph-saas-mcp</code>），零运行时依赖复用 13 个图谱工具，支持软链执行、环境变量覆盖与凭据脱敏。<br><br>
      <a href="https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md">DSH 与 MCP 接入指南</a>
    </td>
  </tr>
</table>

## 工程路线与交付边界

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/roadmap-v2-dark.svg">
  <img alt="k-graph-saas 已完成 v1.0 至 v1.6 全部七个阶段工程交付，包含多租户并发压测、实时图刷新前端回归与标准 MCP 多智能体生态适配。" src="assets/roadmap-v2-light.svg" width="100%">
</picture>

- **已交付（v1.0 – v1.6，7/7 全绿收官）**：多租户知识图谱 SaaS 底座、1–8 跳可核验证据链与离线报告、专题研究与 3D 演化大屏、四范式图谱洞察、`@k-graph-saas/dsh-plugin` 与 `k-graph-saas-mcp` 标准 MCP 生态、12 租户图谱并发压测（`445.41 ops/s`，`0` 泄漏），以及播放期实时图刷新前端回归。
- **按需手工探针边界（需外部硬件 / 密钥）**：Linux/KVM `Cube` 强隔离硬件探针（`cube-hosted-probe.yml`）、付费外部模型供应商在线探针（`real-provider-probe.yml`）与运行中 Compose 拓扑的 `graph --mode live` 在线压测，按仓库测试规范作为独立手工工作流执行。

## 技术栈与验证体系

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-v2-dark.svg">
  <img alt="技术栈与自动化验证矩阵：后端图谱底座、前端与 MCP 多智能体生态、以及全链路自动化验证门禁。" src="assets/stack-v2-light.svg" width="100%">
</picture>
