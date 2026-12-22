# Agent 工程知识库（Wiki）

> 最后更新：2026-12-22

> 本目录是独立于课程主线的**来源驱动知识库（LLM Wiki）**：保留 X 长文原文与配图，按「原文 → 摘要 → 概念/实体/对比」组织，与仓库中的课程章节互相链接、独立维护。

## 总览

- [总览：从 Agent 方法论到 Pi 工程实现与工具层设计](overview.md) — 四篇文章的综合脉络：Agent 方法论 → Pi 工程实现 → 上下文压缩机制 → 工具层与薄 Harness。

## Sources（原文摘要）

- [Mori：Harness, Loop and Graph](sources/mori-harness-loop-graph.md) — Mori：Agent 之外的三层——Harness（空间）、Loop（时间）、Graph（路线），以及排错、落地与清单。
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](sources/pi-architecture-harness.md) — Pi v1.8 源码拆解：主链路三包、AgentSession、配套能力包、Durable Harness 与 Evals。
- [ok，这是我关于上下文压缩所知道的一切](sources/context-compression-everything.md) — 上下文压缩：为什么压、几种做法的成本/缓存权衡、何时压、摘要质量。
- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](sources/mcp-agent-tool-design.md) — 从 CLI 回到 MCP：为 Agent 设计工具的三大支柱（做/存/推）、薄 Harness 与五把自检尺子。

## Entities

- [Pi（Agent 系统）](entities/pi.md) — Pi v1.8：一个极简、模块化的 Agent 系统及其包地图与设计要点。

## Concepts

- [Agent Harness（智能体工作空间）](concepts/agent-harness.md) — Harness 是模型之外的工作空间：契约、地图、工具、外部记忆、权限墙与追踪。
- [Agent Loop（证据驱动的循环）](concepts/agent-loop.md) — Loop 是用证据而非自信驱动的持续尝试：证据阶梯、L0–L5、三个出口与常见病理。
- [Agent Graph（多循环编排）](concepts/agent-graph.md) — Graph 是多个循环之间的路线：五要素、四种形状、早启动测试、边契约与关卡。
- [AgentSession（Pi 的会话中枢）](concepts/agent-session.md) — Pi 的 AgentSession：唯一连接上下的中枢，事件溯源、追加式持久化、压缩与树状分支。
- [Context Compression（上下文压缩）](concepts/context-compression.md) — 长会话的上下文压缩：切点、摘要、缓存成本与 Pi 的实现细节。
- [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md) — 前缀缓存严格逐位匹配，决定压缩策略的成本与首 token 延迟。
- [Durable Harness（持久化执行 Harness）](concepts/durable-harness.md) — Durable Harness：持久任务状态机、原子提交、中断恢复与远程执行。
- [Agent Evals（Agent 行为评测）](concepts/agent-evals.md) — Agent 行为评测：真实 AgentSession、隔离环境、A/B 对照与 Blocked Pair。
- [Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md) — 面向 Agent 的工具设计：补齐 App 层、做/存/推三大支柱、五模块范式与自检尺子。
- [Record System（工具层记录系统）](concepts/record-system.md) — 工具层记录系统：100% 保真底账、LOD 分级披露、共享的工具层 Memory。
- [Thin Harness（薄 Harness × 独立工具层）](concepts/thin-harness.md) — 薄 Harness × 独立工具层：定制化下沉到工具侧，沙盒只是 Agent Loop 上的一个工具。

## Comparisons

- [Harness / Loop / Graph 与 Pi 模块的对应](comparisons/harness-loop-graph-vs-pi.md) — 把 Mori 的三层方法论映射到 Pi 的真实模块，看概念如何落地。
- [上下文压缩策略对比](comparisons/context-compression-strategies.md) — 滑动窗口、分块摘要、全量摘要、尾部追加总结四种压缩策略对比。
- [CLI 与 MCP：2026 年的路线与边界](comparisons/cli-vs-mcp.md) — CLI 与 MCP 的 2026 年路线回顾：不是二选一，而是如何为 Agent 设计工具。

## Meta

- [日志](log.md) — 摄入、查询与维护日志（append-only）。

## 原文目录

| 原文 | 作者 | 发布 | 原帖 |
| --- | --- | --- | --- |
| [Harness, Loop and Graph: How to Build AI Agents That Actually Finish the Job](raw/mori-harness-loop-graph.md) | Mori（@0xjmori） | 2026-12-12 | [X](https://x.com/0xjmori/status/2131733742292963674) |
| [一文读懂 Pi 架构设计：从零理解一个 Agent Harness](raw/pi-architecture-harness.md) | A Agent by CAT（@jasonbuildai） | 2026-12-16 | [X](https://x.com/jasonbuildai/status/2133065206184173833) |
| [ok，这是我关于上下文压缩所知道的一切](raw/context-compression-everything.md) | chengyongru（@chengyongru） | 2026-12-16 | [X](https://x.com/chengyongru/status/2133118826011357482) |
| [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](raw/mcp-agent-tool-design.md) | yan5xu（@yan5xu） | 2026-12-21 | [X](https://x.com/yan5xu/status/2134976432480944478) |

## 与课程章节的对应

| 课程章节 | 可参考的 wiki 文档 |
| --- | --- |
| [01 · Agent 的本质：循环 + 工具 + 状态](../01-地基/01-Agent的本质.md) | [Agent Loop（证据驱动的循环）](concepts/agent-loop.md)、[Agent Harness（智能体工作空间）](concepts/agent-harness.md)、[Mori：Harness, Loop and Graph](sources/mori-harness-loop-graph.md) |
| [02 · Prompt 工程（Prompt Engineering）](../01-地基/02-Prompt工程.md) | [Agent Harness（智能体工作空间）](concepts/agent-harness.md) |
| [04 · 上下文工程（Context Engineering）](../02-数据与记忆/04-上下文工程.md) | [Context Compression（上下文压缩）](concepts/context-compression.md)、[KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md)、[上下文压缩策略对比](comparisons/context-compression-strategies.md)、[ok，这是我关于上下文压缩所知道的一切](sources/context-compression-everything.md)、[AgentSession（Pi 的会话中枢）](concepts/agent-session.md) |
| [06 · 记忆与状态（以 TRAE 本地记忆为例）](../02-数据与记忆/06-记忆与状态.md) | [Record System（工具层记录系统）](concepts/record-system.md)、[AgentSession（Pi 的会话中枢）](concepts/agent-session.md) |
| [09 · Agent 的四种设计模式（Agentic Design Patterns）](../03-编排/09-Agent的四种设计模式.md) | [Agent Loop（证据驱动的循环）](concepts/agent-loop.md)、[Agent Graph（多循环编排）](concepts/agent-graph.md)、[Harness / Loop / Graph 与 Pi 模块的对应](comparisons/harness-loop-graph-vs-pi.md) |
| [10 · 工具使用与代码执行（Tool use：Function Calling / Code Execution / MCP）](../03-编排/10-工具使用与代码执行.md) | [Agent Tool Design（面向 Agent 的工具设计）](concepts/agent-tool-design.md)、[Record System（工具层记录系统）](concepts/record-system.md)、[Thin Harness（薄 Harness × 独立工具层）](concepts/thin-harness.md)、[CLI 与 MCP：2026 年的路线与边界](comparisons/cli-vs-mcp.md)、[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](sources/mcp-agent-tool-design.md) |
| [11 · 反思与自我修正（Reflection）](../03-编排/11-反思与自我修正.md) | [Agent Loop（证据驱动的循环）](concepts/agent-loop.md)、[Agent Evals（Agent 行为评测）](concepts/agent-evals.md) |
| [12 · Planning & Execution（规划与执行）](../03-编排/12-规划.md) | [Agent Graph（多循环编排）](concepts/agent-graph.md) |
| [13 · Multi-agent 协作（多智能体）](../03-编排/13-多Agent协作.md) | [Agent Graph（多循环编排）](concepts/agent-graph.md)、[Durable Harness（持久化执行 Harness）](concepts/durable-harness.md)、[Pi（Agent 系统）](entities/pi.md) |
| [15 · 评测与错误分析（Evaluating Agentic AI）](../04-工程化/15-评测与错误分析.md) | [Agent Evals（Agent 行为评测）](concepts/agent-evals.md)、[Pi v1.8 架构设计：从零理解一个 Agent Harness](sources/pi-architecture-harness.md) |
| [16 · 成本与延迟优化（Benchmarking Latency & Cost）](../04-工程化/16-成本与延迟优化.md) | [KV Cache 与前缀缓存](concepts/kv-cache-prefix-caching.md)、[Context Compression（上下文压缩）](concepts/context-compression.md) |
