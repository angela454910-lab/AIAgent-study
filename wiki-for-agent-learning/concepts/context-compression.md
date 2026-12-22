---
tags: [concept, context-compression, memory]
date: 2026-12-22
sources: 2
---

# Context Compression（上下文压缩）

上下文压缩是在对话接近模型上下文窗口上限时，把旧内容替换为摘要（或丢弃），让会话能继续下去的技术。[ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md) 从成本与缓存角度讲"为什么/怎么做/何时做"；[Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 中的 [AgentSession（Pi 的会话中枢）](agent-session.md) 给出了一套生产级实现。

## 为什么要压缩

- 上下文长度在模型训练时确定，受 O(n²) 复杂度与注意力稀释限制，厂商在 API 层限制；超限会直接报错。
- 第一目的是让 Agent 聊得再久也不会突然弹出"上下文超限"。
- 但压缩方式会显著影响 [KV Cache 与前缀缓存](kv-cache-prefix-caching.md) 命中率、成本与首 token 延迟。

## 主要策略

详见 [上下文压缩策略对比](../comparisons/context-compression-strategies.md)，这里只列要点：

1. **滑动窗口**：最早消息移出窗口 → 每轮都破坏前缀缓存，TTFT 慢、成本高。
2. **分块摘要**：攒一批把前一半压成摘要 → 批量失效一次，但后半段仍不命中缓存，且有摘要遗漏风险。
3. **全量摘要**：把全部历史总结后从摘要重新开始 → 质量假设高，总结 1M 上下文的成本高（原文举例约 1–2 元）。
4. **尾部追加总结（推荐）**：不另起请求，而是在对话末尾追加一句让 Agent 总结已知内容 → 命中缓存价（原文举例 0.02 元/1M token），协议无关，也兼容自带服务端压缩的 provider。
5. **滚动压缩**：大窗口模型不可用时用小窗口模型逐步压（`[a,b,c,d] → [ab,c,d] → [abc,d]`）。
6. **失败降级**：重试 → 仍失败则丢弃部分内容只留末尾；这可能是用户遇到"Agent 突然忘了上一句"的原因。

## 何时压缩

- 不能等 API 报超限，要预留生成摘要的空间。
- token 估算：中文约 0.7–1.5 字/token，英文约 3–4 字母/token；也可调厂商 API 或用本地 tokenizer（跨厂商估算可能偏差大）；已发送给 provider 的前缀可复用返回的 token 字段。
- 利用缓存生命周期：KV Cache 会超时，可在对话空闲、缓存快失效时主动压缩；摘要还可复用作 Agent Memory。
- 约束：API 对 user/assistant/tool 等角色排列有要求，不能随意切列表。

## 摘要质量为何通常够用

- SOTA 模型总结能力强 + 合理的压缩提示；
- 工作区本身是潜在上下文空间（忘了 `xxx.py` 细节会因 CI 报错重读）；
- 可提供搜索历史对话的工具——压缩的只是发给 API 的部分，完整对话仍在数据库。

## Pi 的工程实现

[AgentSession（Pi 的会话中枢）](agent-session.md) 的压缩流程：估算 token（文本字符数 ÷ 4，图片折算，系统提示与工具声明计入）→ 以 `当前用量 > 模型窗口 − 预留量` 判断 → 选合法切点（轮次开始处，从最新往回累加到保留预算）→ 尾部工具结果超预算时连前面的工具调用一起保留，避免"有结果、没调用"的残缺现场 → 必要时拆"历史摘要 + 轮次前缀" → 生成结构化检查点式摘要（支持增量更新、提取改过的文件）→ **追加**一条压缩记录（摘要、保留起点、压缩前 token、当时的系统提示与工具状态）。  
拼上下文：系统提示 + 摘要 + 最近原始消息；旧消息保留在存储中，只是不再进入视图。

## Related

- [ok，这是我关于上下文压缩所知道的一切](../sources/context-compression-everything.md)
- [KV Cache 与前缀缓存](kv-cache-prefix-caching.md)
- [上下文压缩策略对比](../comparisons/context-compression-strategies.md)
- [AgentSession（Pi 的会话中枢）](agent-session.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)

## 对应课程章节

- [04 · 上下文工程（Context Engineering）](../../02-数据与记忆/04-上下文工程.md)
- [16 · 成本与延迟优化（Benchmarking Latency & Cost）](../../04-工程化/16-成本与延迟优化.md)
