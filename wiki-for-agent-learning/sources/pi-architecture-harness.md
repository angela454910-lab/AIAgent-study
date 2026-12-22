---
tags: [source, pi, agent-harness, architecture, durable-execution, evals]
date: 2026-12-22
sources: 1
---

# Pi v1.8 架构设计：从零理解一个 Agent Harness

原文：[raw/pi-architecture-harness.md](../raw/pi-architecture-harness.md)  
作者：A Agent by CAT（@jasonbuildai）· 发布：2026-12-16 · [原帖](https://x.com/jasonbuildai/status/2133065206184173833) · [原文](https://x.com/i/article/2133061432275259392)

## 一句话总结

以 Pi v1.8（2026 年 12 月初）源码为样本，拆解一个成熟 Agent Harness 的四个部分：Coding Agent 主链路、五个配套能力包、独立的 Durable Harness 路线、评测体系。

## 核心要点

1. **Pi 的四大部分。** ① Coding Agent 主链路：`pi-ai`、`pi-agent-core`、`pi-coding-agent`（重中之重）；② 配套能力包：`pi-tui`、`pi-mcp`、`pi-codemode`、`pi-schema`、`pi-telemetry`；③ Durable Harness：`chord`、`pi-durable`、`pi-env`；④ 评测：`packages/evals`。见 [Pi（Agent 系统）](../entities/pi.md)。
2. **三个主包各管一件事。** `pi-ai` 是协议归一化层（统一请求契约、统一事件流、统一认证、统一用量与成本）；`pi-agent-core` 是通用执行内核（Agent 状态、Agent Loop、Tool Calling、Event System、Queues & Control、Integration & Types 六项职责）；`pi-coding-agent` 把模型、工具、上下文、会话、扩展装配成完整产品。
3. **两条路径与一个闭环。** 模型通信路径负责思考与决策，工具执行路径负责把决策变成操作；Agent Loop 将两条路径连成"模型推理 → 工具执行 → 结果反馈 → 再次推理"的闭环。
4. **`StreamFn` 是函数规范而非具体函数。** 循环只约定"接收模型、上下文、选项，返回事件流"的形状，具体实现通过依赖注入传入（`streamSimple` 直连厂商，`streamProxy` 走代理），循环不认识任何厂商。
5. **AgentSession 是 Pi 的中枢。** 运行模式（交互/打印/RPC）只是 I/O 外壳，共用同一个 AgentSession；它对外承担六件事：状态与事件、会话持久化、模型与切换、上下文压缩、Bash 执行、分支与恢复。与内核只通过挂钩子、订阅事件、投队列三条通道配合。详见 [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)。
6. **配套能力包通过接口接入，不改主链路控制流。** `pi-tui` 差异渲染；`pi-mcp` 外部工具与认证/限流；`pi-codemode` 受限 JS 沙箱（只有脚本最终输出回模型）；`pi-schema` 编译式 JSON Schema 校验；`pi-telemetry` 默认空实现的观测契约。
7. **Durable Harness 是第二条主线。** 面向长期运行、持久化、故障恢复与远程执行；四层为底层五包 → `pi-durable`（持久化内核 + Agent 编排层）→ `pi-env`（SSH 远程执行）→ `p3/p4` 宿主应用。核心机制包括串行变更线与原子提交、持久 Task 状态机、GenerationTask/ToolTask 检查点与重放策略。详见 [Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)。
8. **Evals 评的是真实 Agent 行为。** 基于 Vitest + vitest-evals，评测用例放在主仓库 `packages/evals`；三类任务：Host Smoke、Documentation Audit、Documentation-lift A/B 对照；采用独立临时环境、每任务独立 Docker 容器、多类型 Judge、配对与 Blocked Pair 机制。详见 [Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)。

## 关键论断

- 会话供给条件、接收过程；循环只负责转，把模型抽象成函数；模型层只负责翻译协议。三者之间只有数据流，没有共享状态。
- 工具调度在 `pi-agent-core`，工具实现在 `pi-coding-agent`；执行动作由内核发起，执行效果发生在 coding-agent 的代码里。
- AgentSession 的设计哲学：从不修改过去，只不断追加现在，再用一个指针决定"现在从哪条路看过去"。
- Coding Agent Harness 解决"如何构建交互式 Coding Agent"；Durable Harness 解决"如何长期运行、持久化管理、故障恢复和远程执行"。

## 开放问题

- 文章明确指出 `packages/evals` 尚未为 Durable Harness 建立独立的行为评测体系。
- `pi-env` 已实现 SSH 远程执行，但 v1.8.0 中可见的 This device Agent 工具执行仍以本地环境为主。
- Mori 方法论中的独立评审（L2）、停滞出口（stall exit）与 Pi 各模块的对应关系，文章没有逐一映射。

## Related

- [Pi（Agent 系统）](../entities/pi.md)
- [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)
- [Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)
- [Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)
- [Harness / Loop / Graph 与 Pi 模块的对应](../comparisons/harness-loop-graph-vs-pi.md)

## 对应课程章节

- [15 · 评测与错误分析（Evaluating Agentic AI）](../../04-工程化/15-评测与错误分析.md)
