---
tags: [concept, kv-cache, inference, cost]
date: 2026-12-22
sources: 1
---

# KV Cache 与前缀缓存

大模型推理中的前缀缓存（KV Cache / prompt caching）：相同前缀的请求可以复用已计算的 KV 状态，从而降低价格与首 token 延迟（TTFT）。[ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md) 把它作为上下文压缩策略的核心约束来讲。

## 关键性质

- **从第 0 个 token 开始逐位严格匹配**：只要前面挤掉一条消息，后面整体前移，从第一个错位点开始，后面的缓存全部失效。
- **工具定义也会影响缓存**：很多 provider 把工具定义放在上下文开头；即使 system prompt 和后续消息没变，工具定义变化也可能让 `cache rate = 0`。[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md) 指出这逼出两个约束：运行中不能动态加载/切换工具；开局就必须把所有可能用到的工具摆上，叠加粗糙 MCP 的全量 schema 会占用上下文并分散注意力。
- **缓存命中便宜、未命中贵**；未命中还要重新 prefill，导致 TTFT 明显变慢。
- **缓存会超时**：KV Cache 占用昂贵内存，通常几分钟到十几分钟失效；有些厂商能卸载到磁盘、有效期更长（原文举例 DeepSeek 的卸载与高命中率、OpenAI 宣称 Codex session 的 KV Cache 不过期）。

## 对压缩策略的影响

- 朴素滑动窗口每轮都让前缀错位 → 缓存持续失效。
- 分块摘要把前半段替换成摘要后，后半段仍无法命中缓存。
- 在对话末尾追加总结指令、让 Agent 自己总结，可以复用整段对话的前缀 → 按缓存命中价计费（原文举例 0.02 元/1M token，对比另起请求总结 1M 上下文约 1–2 元；价格随厂商与时间变化，仅作量级参考）。
- 可在对话空闲、缓存快失效前主动压缩，避免冷启动重新 prefill；摘要还能留作 Agent Memory。

> [!note] 时效性
> 文中的价格、缓存有效期与厂商行为均为 2026-12 作者举例，不是长期事实。

## Related

- [ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md)
- [Context Compression（上下文压缩）](context-compression.md)
- [上下文压缩策略对比](../comparisons/context-compression-strategies.md)
- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md)
- [Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)

## 对应课程章节

- [04 · 上下文工程（Context Engineering）](../../02-数据与记忆/04-上下文工程.md)
- [16 · 成本与延迟优化（Benchmarking Latency & Cost）](../../04-工程化/16-成本与延迟优化.md)
