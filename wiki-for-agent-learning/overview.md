---
tags: [overview, synthesis]
date: 2026-12-22
sources: 4
---

# 总览：从 Agent 方法论到 Pi 工程实现与工具层设计

这四篇文章构成一条由抽象到具体、再回到架构边界的线索：[Mori：Harness, Loop and Graph](sources/mori-harness-loop-graph.md) 给出"模型之外的三层"方法论；[Pi v1.8 架构设计：从零理解一个 Agent Harness](sources/pi-architecture-harness.md) 用 Pi v1.8 源码展示一个成熟 Harness 如何把这些概念工程化；[ok，这是我关于上下文压缩所知道的一切](sources/context-compression-everything.md) 把其中"上下文压缩"拆到成本与缓存层面；[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](sources/mcp-agent-tool-design.md) 则回答 Harness 与工具之间的边界——业务复杂度应下沉到工具层，Harness 退回薄层。

## 核心命题

1. **Agent 能否把活干完，取决于模型之外的结构。** Mori 把"everything around the model"分成三层：[Agent Harness（智能体工作空间）](concepts/agent-harness.md)（空间，回答"它能干活吗"）、[Agent Loop（证据驱动的循环）](concepts/agent-loop.md)（时间，回答"它证明了吗"）、[Agent Graph（多循环编排）](concepts/agent-graph.md)（路线，回答"接下来发生什么"）。三层由内向外嵌套：模型在循环里跑，循环是图里的节点，图在 Harness 里运行。
2. **Pi 是这套方法论的一份工程实现。** [Pi（Agent 系统）](entities/pi.md) 把系统拆成三个主包（`pi-ai` 协议归一化、`pi-agent-core` 执行内核、`pi-coding-agent` 装配与产品化）、五个配套能力包、独立的 [Durable Harness（持久化执行 Harness）](concepts/durable-harness.md) 路线以及 [Agent Evals（Agent 行为评测）](concepts/agent-evals.md) 评测体系。
3. **长会话的可持续性取决于上下文压缩与缓存经济学。** [Context Compression（上下文压缩）](concepts/context-compression.md) 的目标不只是"不报超限"，还要尽量不破坏 [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md)；作者推荐的"尾部追加总结"利用缓存命中价，比另起请求总结便宜一个数量级（原文举例）。
4. **Harness 要薄，业务复杂度进工具层。** 给 Agent 的工具不是 REST 包装，而是补齐被砍掉的 App 层：[Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md) 的做（Tools/Tasks/Elicitation + `<hint>`）、存（[Record System（工具层记录系统）](concepts/record-system.md)）、推（Events）三大支柱；与业务域绑定的状态、防呆、异步托管与唤醒策略应放在工具侧，Harness 只保留通用循环、上下文调度、协议消费与通用呈现层安检（见 [Thin Harness（薄 Harness × 独立工具层）](concepts/thin-harness.md)）。

## 概念地图

- 方法论层：[Agent Harness（智能体工作空间）](concepts/agent-harness.md) · [Agent Loop（证据驱动的循环）](concepts/agent-loop.md) · [Agent Graph（多循环编排）](concepts/agent-graph.md)
- 工程实现层：[Pi（Agent 系统）](entities/pi.md) · [AgentSession（Pi 的会话中枢）](concepts/agent-session.md) · [Durable Harness（持久化执行 Harness）](concepts/durable-harness.md) · [Agent Evals（Agent 行为评测）](concepts/agent-evals.md)
- 单点机制层：[Context Compression（上下文压缩）](concepts/context-compression.md) · [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md)
- 工具与架构边界层：[Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md) · [Record System（工具层记录系统）](concepts/record-system.md) · [Thin Harness（薄 Harness × 独立工具层）](concepts/thin-harness.md)
- 对照阅读：[Harness / Loop / Graph 与 Pi 模块的对应](comparisons/harness-loop-graph-vs-pi.md) · [上下文压缩策略对比](comparisons/context-compression-strategies.md) · [CLI 与 MCP：2026 年的路线与边界](comparisons/cli-vs-mcp.md)

## 交叉印证与张力

- **"六件事"不是同一组。** Mori 的 Harness 六件事是契约、地图、窄工具、外部记忆、权限墙、追踪；Pi 的 AgentSession 六件事是状态与事件、持久化、模型切换、上下文压缩、Bash 执行、分支恢复。两者是"设计原则"与"某个产品的职责划分"的关系，不能直接等同（见 [AgentSession（Pi 的会话中枢）](concepts/agent-session.md)）。
- **Loop 与证据。** Mori 要求"凭证据循环"、设成功/预算/停滞三个出口；Pi 的 `pi-agent-core` 提供了执行循环、事件、队列与中断控制等机制，但评测与可靠性更多由 [Agent Evals（Agent 行为评测）](concepts/agent-evals.md) 和 [Durable Harness（持久化执行 Harness）](concepts/durable-harness.md) 的任务状态机承接。Pi 文章没有明确描述与 Mori "stall exit" 一一对应的机制，这是一个值得对照源码确认的缺口。
- **压缩的两种视角互补。** Pi 文章给出工程实现（合法切点、尾部工具调用连带保留、两段摘要、追加压缩记录）；上下文压缩文章解释成本与缓存约束（为什么滑动窗口破坏 KV Cache、为什么尾部追加总结更便宜、何时主动压）。详见 [Context Compression（上下文压缩）](concepts/context-compression.md) 与 [上下文压缩策略对比](comparisons/context-compression-strategies.md)。
- **Durable Harness 与 Graph 的关系。** Mori 的 Graph 强调多循环间的编排；Pi 的 [Durable Harness（持久化执行 Harness）](concepts/durable-harness.md) 把任务做成可持久化状态机、依赖唤醒与重放策略，可看作"编排 + 持久化 + 恢复"的工程化形态，但 Pi 文章将其定位为面向长期运行/远程执行的独立主线，而非交互式 Coding Agent 的 Graph 层。
- **工具设计与 Mori 的 Harness 原则互相呼应。** Mori 的"窄工具""规则写两遍（指南 + 机器检查）"在工具层对应"意图级动作 + `<hint>` 动态引导 + 执行边界审批/凭据隔离"；工具 schema 位于请求头部也是 [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md) 中"工具定义变化导致缓存归零"的另一面（[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](sources/mcp-agent-tool-design.md)）。
- **Pi 的极简路线被放在"薄 Harness"讨论里。** 第四篇把"模型 + 沙盒 + bash"的 Pi 视为下限极高的极简派代表，同时指出其上限：进入真实业务精细化优化时，需要把业务定制放到工具侧而不是把沙盒或主循环越改越重（见 [Thin Harness（薄 Harness × 独立工具层）](concepts/thin-harness.md)）。

## 待探索的问题

- Mori 的 checklist 在 Pi 源码里哪些已有对应实现、哪些仍依赖宿主或提示词约定？
- L2 独立评审、L5 把失败归档回 Harness 的闭环，在 Pi 的 Evals 与扩展/Hook 体系里如何落地？
- 上下文压缩的摘要质量如何度量？除了重读文件、搜索历史对话工具，还有哪些兜底设计？
- 尾部追加总结在工具定义变化、多厂商协议差异、模型拒绝总结等边界下如何稳健实现？
- 动态载入工具的**发现召回率（Tool Discovery Recall）**：工具定义移出请求头后，服务涨到几十上百个时模型如何准确想起某个工具？语义检索与常驻摘要各有什么取舍？（[Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md)）
- 薄 Harness 内部的执行体边界、事件路由与跨任务上下文如何切分？（作者预告下一篇）

## Related

- [Mori：Harness, Loop and Graph](sources/mori-harness-loop-graph.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](sources/pi-architecture-harness.md)
- [ok，这是我关于上下文压缩所知道的一切](sources/context-compression-everything.md)
- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](sources/mcp-agent-tool-design.md)
