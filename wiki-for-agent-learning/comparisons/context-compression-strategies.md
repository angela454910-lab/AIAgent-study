---
tags: [comparison, context-compression, kv-cache, cost]
date: 2026-12-22
sources: 2
---

# 上下文压缩策略对比

基于 [ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md)（成本与缓存视角）与 [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 中 [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md) 的实现，对常见压缩策略做对比。

## 策略对比

| 策略 | 做法 | KV 缓存影响 | 成本 | 主要风险 |
|---|---|---|---|---|
| 滑动窗口 | 最早的消息直接移出窗口 | 每轮前缀错位，缓存持续失效 | 未命中价 + 重复 prefill，高 | TTFT 慢；工具定义变化也会让缓存归零 |
| 分块摘要 | 攒一批，把前 100 条/前一半总结成一条，后半保留 | 从每轮失效变成批量失效一次；后半段仍不命中 | 中等 | 摘要可能遗漏关键点；后半段仍无法命中缓存 |
| 全量摘要 | 全部历史总结成摘要，从零开始新对话 | 需另起总结请求，难复用缓存 | 总结 1M 上下文约 1–2 元（原文举例） | 成本高；强依赖摘要质量 |
| 尾部追加总结（推荐） | 快触上限时在对话末尾追加一句，让 Agent 总结已知内容，再清空上下文 | 复用整段对话前缀，按缓存命中价计费 | 低（原文举例 0.02 元/1M token） | 依赖模型配合；模型可能误判为套 system prompt 而拒绝；依赖摘要质量 |
| 滚动压缩 | 大窗口不可用时用小窗口逐步压：`[a,b,c,d] → [ab,c,d] → [abc,d]` | 复用不如极限场景 | 取决于轮次 | 多次摘要叠加误差；缓存复用有限 |
| 失败降级 | 压缩失败先重试，再丢弃部分内容只留末尾 | — | 低 | 用户可能感觉 Agent"突然忘了上一句" |

> [!note] 价格与模型为原文举例
> 文中以 DeepSeek 4.1 Flash 为例（2026-12）：全量总结 1M 上下文约 1 元、高峰期约 2 元；缓存命中价 0.02 元/1M token。价格与缓存政策会变化，此处只表示量级差异。

## 共同约束

- **协议兼容**：尾部追加总结本质是在消息列表末尾追加内容，协议无关；对自带服务端压缩的 provider（如 OpenAI Responses API 的加密压缩结果）也能配合。
- **消息排列**：各厂商对 user / assistant / tool / tool result 的顺序有要求，不能随意切列表。
- **触发时机**：不能等 API 报超限；要预留生成摘要的空间；可估算 token（中文约 0.7–1.5 字/token，英文约 3–4 字母/token），或复用 provider 返回的 token 字段。
- **缓存生命周期**：KV Cache 会超时（几分钟到十几分钟），可在对话空闲、缓存快失效前主动压缩；摘要还能复用作 Agent Memory。

## Pi 的实现补充

[AgentSession（Pi 的会话中枢）](../concepts/agent-session.md) 的工程细节可与上述策略互补：
- 切点只选合法位置（通常轮次开始），从最新往回累加到保留预算；
- 尾部工具结果超预算时连前面的工具调用一起保留，避免"有结果、没调用"；
- 切点落在一轮中间时拆成"历史摘要 + 轮次前缀"；
- 摘要要求结构化检查点、可增量更新、提取改过的文件；
- 压缩是**追加一条压缩记录**，旧消息不删，只是拼上下文时用摘要替代其之前内容；
- 拼出的视图 = 系统提示 + 摘要 + 最近保留的原始消息。

## Related

- [ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md)
- [Context Compression（上下文压缩）](../concepts/context-compression.md)
- [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)
- [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)

## 对应课程章节

- [04 · 上下文工程（Context Engineering）](../../02-数据与记忆/04-上下文工程.md)
