---
tags: [comparison, harness, loop, graph, pi]
date: 2026-12-22
sources: 2
---

# Harness / Loop / Graph 与 Pi 模块的对应

把 [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md) 的三层方法论映射到 [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 描述的真实模块，用来检验"概念如何落地"以及"哪些还只是原则"。

## 总映射

| Mori 的层 | 回答的问题 | Pi 中的主要承载 | 落地程度 |
|---|---|---|---|
| [Agent Harness（智能体工作空间）](../concepts/agent-harness.md) | 它能干活吗？ | `pi-coding-agent`（[AgentSession（Pi 的会话中枢）](../concepts/agent-session.md) + 能力/资源六张卡）、五个配套能力包、[Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md) 的存储与执行环境 | 高：工具、上下文、权限/信任、会话、日志/遥测、沙箱、扩展都有对应 |
| [Agent Loop（证据驱动的循环）](../concepts/agent-loop.md) | 它证明了吗？ | `pi-agent-core` 的 Agent Loop（事件、队列、Abort）、[Agent Evals（Agent 行为评测）](../concepts/agent-evals.md) 的外部评测 | 部分：执行循环与事件机制完整；"凭证据停止/停滞出口/独立裁判"不是单一模块，需要靠工具、提示词、评测或宿主约定补齐 |
| [Agent Graph（多循环编排）](../concepts/agent-graph.md) | 接下来发生什么？ | [Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md) 的 Task 状态机、Scheduler、GenerationTask/ToolTask 依赖唤醒 | 部分：持久编排能力存在，但 Pi 把它定位为长期运行/远程执行的独立主线，而非交互式 Coding Agent 的 Graph 层 |

## 逐项对照

### Harness 六件事

| Mori 的原则 | Pi 对应 |
|---|---|
| 契约与 `done_when` | 文章未展示内建契约对象；主要落在系统提示、任务描述与扩展/Hook 中（[AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)） |
| 地图而非手册 | `AGENTS.md` 式上下文资源由 `pi-coding-agent` 装配；Evals 的 Docs-lift 正是在量化"文档有没有用"（[Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)） |
| 窄工具 | 工具集（read/write/edit/bash）由 `pi-coding-agent` 提供实现，内核校验参数；`pi-schema` 统一校验；`pi-mcp` 接入外部工具 |
| 对话外记忆 | 会话存储、追加式历史、树状分支与压缩记录（[AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)）；Durable 的 Conversation/Storage（[Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)） |
| 墙而非愿望 | 设置与信任、工具权限、沙箱（`pi-codemode`）、审批可做成持久任务（[Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)） |
| 追踪 | 事件系统 + `pi-telemetry`（默认空实现，不记录正文）；Evals 保存完整 Session（[Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)） |

### Loop 的实践

| Mori 的实践 | Pi 对应 / 说明 |
|---|---|
| 证据强弱阶梯 | `pi-agent-core` 不内建证据分级；L1 依赖测试/构建等工具，L2 独立评审在 Pi 文章中没有专门模块 |
| 循环阶梯 L0–L5 | Agent Loop 对应 L0/L1 载体；Evals 接近 L5 的度量基础；L3 的跨会话状态可由追加历史/PROGRESS 类文件承担；L4 由 Durable 的定时/事件唤醒思路承接 |
| 三个出口 | Durable 有"重启次数上限"避免无限重试；交互式主链路是否内建 stall exit 未见描述 |
| 奖励作弊的结构性修复 | `pi-codemode` 中工具调用仍走内核完整管线，权限检查在宿主侧（见 [Pi（Agent 系统）](../entities/pi.md)） |

### Graph 的原则

| Mori 的原则 | Pi 对应 / 说明 |
|---|---|
| 节点/边/状态/路由/关卡 | Durable 的 Task、依赖唤醒、Conversation、Scheduler、Hook/审批可类比；但并非以"图画布"形式暴露 |
| 副作用后置与重放 | ToolTask 先写执行意图再执行；恢复时按工具声明的重放策略处理（[Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)） |
| 独立上下文 | 会话分支与独立 Session 支持隔离；多 worker 并行编排未在文章主链路展开 |
| 按撤销代价设关卡 | 扩展与 Hook 支持人工审批；具体分级策略属于宿主应用责任 |

## 结论

- Pi 最强的是 **Harness 工程化**：包边界、事件/队列/钩子、追加式会话、沙箱、校验、遥测、持久任务与评测都有清晰落点。
- **Loop 的"证据治理"与 Graph 的"多循环编排"** 在 Pi 中更多是能力件 + 约定，而不是一个名为 Loop/Graph 的模块；这正是 Mori 方法论可以拿来审视 Pi、也可以用来设计宿主应用的地方。
- 两篇来源没有矛盾；差异主要是**抽象层级不同**（方法论 vs 源码拆解）与**产品定位不同**（通用 Coding Agent vs 长期运行 Durable 路线）。

## Related

- [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)
- [Agent Loop（证据驱动的循环）](../concepts/agent-loop.md)
- [Agent Graph（多循环编排）](../concepts/agent-graph.md)
- [Pi（Agent 系统）](../entities/pi.md)
- [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)
- [Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)
- [Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)

## 对应课程章节

- [09 · Agent 的四种设计模式（Agentic Design Patterns）](../../03-编排/09-Agent的四种设计模式.md)
