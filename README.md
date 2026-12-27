<img src="assets/profile.svg" width="100%" alt="kris tan · AI 全栈开发者，做知识图谱与电商工具">

## [k-graph-saas](https://github.com/KrisWuli006/k-graph-saas) &nbsp; [![Stars](https://img.shields.io/github/stars/KrisWuli006/k-graph-saas?style=flat&label=stars&color=27665b&labelColor=1f3045&cacheSeconds=300)](https://github.com/KrisWuli006/k-graph-saas/stargazers) [![Forks](https://img.shields.io/github/forks/KrisWuli006/k-graph-saas?style=flat&label=forks&color=27665b&labelColor=1f3045&cacheSeconds=300)](https://github.com/KrisWuli006/k-graph-saas/forks)

**一个系统停了，哪些客户会受影响？** 我用 Neo4j 和 Milvus 把散落在文档里的线索连成图谱。沿着 1–8 跳关系回查原文，证据不足时明确指出缺了哪一环。

[十分钟离线示例](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/README.md) · [逐跳核对结果](https://github.com/KrisWuli006/k-graph-saas/blob/main/examples/evidence-walk/results.md) · [接入 MCP / DSH](https://github.com/KrisWuli006/k-graph-saas/blob/main/packages/dsh-plugin/README.md)

## 新项目 · 电商 Skills

<p align="center">
  <a href="https://github.com/KrisWuli006/amazon-product-research-skill"><img width="49%" src="assets/research.svg" alt="亚马逊选品与竞品分析 · amazon-product-research-skill"></a>
  <a href="https://github.com/KrisWuli006/ecommerce-product-image-skill"><img width="49%" src="assets/images.svg" alt="电商主图与详情页 · ecommerce-product-image-skill"></a>
</p>

两个工具用同一款随行杯做示例。先看买家在意什么，再决定商品图该拍什么。

- **[亚马逊选品](https://github.com/KrisWuli006/amazon-product-research-skill)**　模拟样本里，20 条评论有 8 条提到难清洗。值得为此改模吗？[看选品报告](https://github.com/KrisWuli006/amazon-product-research-skill/blob/main/report.md)
- **[电商主图](https://github.com/KrisWuli006/ecommerce-product-image-skill)**　从白底主图到杯盖拆洗，用 9 张图展示产品。离线脚本生成分镜和提示词。[看分镜输入](https://github.com/KrisWuli006/ecommerce-product-image-skill/blob/main/references/example.json)

<details>
<summary><strong>k-graph-saas · 系统架构与多租户压测</strong></summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/arch-v2-dark.svg">
  <img alt="12 租户离线压测：445.41 ops/s，P95 52.75 ms，180 次隔离检查未发现跨租户泄漏。" src="assets/arch-v2-light.svg" width="100%">
</picture>

[压测方法与结果](https://github.com/KrisWuli006/k-graph-saas/blob/main/docs/develop-guides/decisions/implemented/2026-12-20-graph-bench-playback-mcp.md) · [压测源码](https://github.com/KrisWuli006/k-graph-saas/blob/main/backend/test/performance/graph_bench.py)

</details>
