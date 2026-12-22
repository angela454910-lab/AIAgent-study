---
tags: [source, context-compression, kv-cache, cost]
date: 2026-12-22
sources: 1
---

# ok，这是我关于上下文压缩所知道的一切

原文：[raw/context-compression-everything.md](../raw/context-compression-everything.md)  
作者：chengyongru（@chengyongru）· 发布：2026-12-16 · [原帖](https://x.com/chengyongru/status/2133118826011357482) · [原文](https://x.com/i/article/2133114708140191744)

## 一句话总结

上下文压缩不只是"防止 API 报超限"，更是一个围绕 KV Cache、成本与摘要质量的工程权衡；作者最推荐的做法是在对话末尾追加总结指令，利用缓存命中价完成压缩，再清空上下文继续。

## 核心要点

1. **为什么压。** 上下文长度在训练时确定，受 O(n²) 复杂度与注意力稀释限制，厂商在 API 层直接限制；压缩的第一个目的是让用户不会聊到一半突然被"上下文超限"打断。
2. **朴素滑动窗口的代价。** 让最早消息退出窗口会破坏 [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)：前缀缓存从第 0 个 token 严格逐位匹配，第一个错位点之后全部失效；缓存不命中更贵，且 prefill 慢导致 TTFT 变差。工具定义常放在上下文开头，工具定义变化同样会让缓存归零。
3. **分块摘要只是折中。** 攒一批再把前半段总结成一条，把"每轮失效"变成"批量失效一次"，但后半段仍无法命中缓存，还引入摘要遗漏风险。
4. **尾部追加总结（作者推荐）。** 不另起请求总结历史，而是在快触上限时顺着对话末尾追加一句，让 Agent 总结已知内容成摘要；这样能蹭到缓存命中价（原文举例 0.02 元/1M token，对比全量总结约 1–2 元），协议无关，也兼容自带服务端压缩的 provider。详见 [上下文压缩策略对比](../comparisons/context-compression-strategies.md)。
5. **滚动压缩与失败降级。** 大窗口模型不可用时可用小窗口模型逐步压（`[a,b,c,d] → [ab,c,d] → [abc,d]`）；压缩失败先重试，再降级为丢弃部分内容、只保留末尾；还要注意各厂商对 user/assistant/tool 消息排列的约束。
6. **什么时候压。** 不能等 API 报错；要预留生成摘要的空间。token 可经验估算（中文约 0.7–1.5 字/token，英文约 3–4 字母/token）、调厂商 API 或本地 tokenizer；已发送给 provider 的前缀可复用返回的 token 字段。KV Cache 会超时，可在对话空闲、缓存快失效时主动压缩，摘要还能复用作 Agent Memory。
7. **摘要质量为何通常够用。** 模型能力配合合理压缩提示；工作区本身是潜在上下文空间（忘了细节会因 CI 报错重读文件）；可以给模型提供搜索历史对话的工具——压缩的只是发给 API 的部分，完整对话仍在数据库。

## 关键论断

- 压缩的代价往往不在摘要本身，而在缓存失效与首 token 延迟。
- 压缩的只是发给 API 的部分，完整历史仍可保留用于检索或恢复。

## 开放问题

- 尾部追加总结依赖模型配合；文中提到模型可能误以为在套 system prompt 而拒绝，绕过技巧易失效。
- 摘要质量的系统化评估方法未展开。
- 价格、模型与缓存有效期均为作者当时的举例，会随厂商和时间变化。

## Related

- [Context Compression（上下文压缩）](../concepts/context-compression.md)
- [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)
- [上下文压缩策略对比](../comparisons/context-compression-strategies.md)

## 对应课程章节

- [04 · 上下文工程（Context Engineering）](../../02-数据与记忆/04-上下文工程.md)
