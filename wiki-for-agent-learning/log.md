# 日志

## [2026-12-22] ingest | Mori：Harness, Loop and Graph
- New: wiki/sources/mori-harness-loop-graph.md
- New: wiki/concepts/agent-harness.md, wiki/concepts/agent-loop.md, wiki/concepts/agent-graph.md
- New: wiki/comparisons/harness-loop-graph-vs-pi.md（占位，随 Pi 文章摄入补齐）
- Updated: wiki/index.md, wiki/overview.md
- Note: raw 文本由 X Article 内容提取，附原文配图 9 张于 raw/assets/mori-harness-loop-graph/。

## [2026-12-22] ingest | Pi v1.8 架构设计：从零理解一个 Agent Harness
- New: wiki/sources/pi-architecture-harness.md
- New: wiki/entities/pi.md
- New: wiki/concepts/agent-session.md, wiki/concepts/durable-harness.md, wiki/concepts/agent-evals.md
- Updated: wiki/concepts/agent-harness.md, wiki/concepts/agent-loop.md, wiki/concepts/agent-graph.md, wiki/comparisons/harness-loop-graph-vs-pi.md, wiki/index.md, wiki/overview.md
- Note: raw 文本由 X Article 内容提取，附原文配图 18 张于 raw/assets/pi-architecture-harness/。

## [2026-12-22] ingest | ok，这是我关于上下文压缩所知道的一切
- New: wiki/sources/context-compression-everything.md
- New: wiki/concepts/context-compression.md, wiki/concepts/kv-cache-prefix-caching.md
- New: wiki/comparisons/context-compression-strategies.md
- Updated: wiki/concepts/agent-session.md, wiki/index.md, wiki/overview.md
- Note: 文中价格与模型名为作者举例（DeepSeek 4.1 Flash），仅作量级参考；配图 4 张于 raw/assets/context-compression-everything/。

## [2026-12-22] lint | 首次建库检查
- Checked: 17 个 wiki 页面；wikilinks 全部可解析，无断链；所有页面均被 [知识库索引](README.md) 收录且有入站链接；frontmatter 齐全。
- Finding: Pi 文章未明确描述与 Mori "stall exit / L2 独立评审"一一对应的机制，已在 [总览：从 Agent 方法论到 Pi 工程实现与工具层设计](overview.md) 与 [Harness / Loop / Graph 与 Pi 模块的对应](comparisons/harness-loop-graph-vs-pi.md) 标为待确认缺口。
- Finding: 上下文压缩文章的价格与缓存有效期属时效性举例，已在 [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md) 与 [上下文压缩策略对比](comparisons/context-compression-strategies.md) 加注说明。

## [2026-12-22] ingest | 从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具
- New: wiki/sources/mcp-agent-tool-design.md
- New: wiki/concepts/agent-tool-design.md, wiki/concepts/record-system.md, wiki/concepts/thin-harness.md
- New: wiki/comparisons/cli-vs-mcp.md
- Updated: wiki/concepts/agent-harness.md, wiki/concepts/agent-loop.md, wiki/concepts/kv-cache-prefix-caching.md, wiki/concepts/durable-harness.md, wiki/entities/pi.md, wiki/index.md, wiki/overview.md
- Note: raw 文本由 X Article 内容提取，附原文配图 5 张于 raw/assets/mcp-agent-tool-design/；文中厂商数据（调用量、Token 节省、失败率）与价格/版本信息均为作者引用，具时效性。

## [2026-12-22] lint | 第四次摄入后检查
- Checked: 新增 5 个页面；全部 wikilinks 可解析；所有页面均被 [知识库索引](README.md) 收录且有入站链接。
- Finding: 第四篇的开放问题"工具发现召回率"与"薄 Harness 执行体边界"已登记在 [总览：从 Agent 方法论到 Pi 工程实现与工具层设计](overview.md) 与 [Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md)。
