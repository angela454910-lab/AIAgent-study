---
tags: [entity, product, pi]
date: 2026-12-22
sources: 1
---

# Pi（Agent 系统）

Pi 是一个以极简和模块化著称的 Agent 系统。[Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 以 Pi v1.8（2026 年 12 月初发布）源码为样本，将其拆成四部分：Coding Agent 主链路、配套能力包、独立的 Durable Harness 路线、评测体系。

## 包地图

| 部分 | 包 | 职责 |
|---|---|---|
| 主链路 | `pi-ai` | 模型接入与协议归一化：统一请求、事件流、认证、用量与成本 |
| 主链路 | `pi-agent-core` | 通用执行内核：Agent 状态、Agent Loop、Tool Calling、Event System、Queues & Control、Integration & Types |
| 主链路 | `pi-coding-agent` | 组装成完整 Coding Agent：运行模式、AgentSession、工具/扩展/模型/上下文/存储/设置 |
| 配套 | `pi-tui` | 终端 UI 组件树与差异渲染 |
| 配套 | `pi-mcp` | MCP 客户端：连接、认证、输出限流、命名空间 |
| 配套 | `pi-codemode` | 受限 JS 沙箱：写代码组合调用工具，只回传脚本最终输出 |
| 配套 | `pi-schema` | 编译式 JSON Schema 校验 |
| 配套 | `pi-telemetry` | 与厂商无关的观测契约，默认空实现 |
| Durable | `chord` | 应用运行时与状态/存储基础设施 |
| Durable | `pi-durable` | 持久化 Harness：会话、任务、工具、扩展、Hook、压缩、存储 |
| Durable | `pi-env` | 基于 SSH 的远程执行环境（RemoteExecutionEnv + 远程 Daemon） |
| 评测 | `packages/evals` | 基于 Vitest + vitest-evals 的 Agent 行为评测 |

## 关键设计

- **协议归一化在 `pi-ai`**：上层只面对同一个 Model、同一种消息与事件流，换厂商只换 Model。
- **依赖注入的 `StreamFn`**：循环只定义模型调用的函数形状，不知道底层厂商；`streamSimple` 直连，`streamProxy` 走代理。
- **AgentSession 是唯一连接上下的中枢**：模式只是 I/O 外壳；会话通过钩子、事件、队列三条通道与内核协作，不改循环代码。详见 [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)。
- **追加式、树状的历史**：记录只追加不修改，`leaf` 指针决定当前上下文，支持回退与分叉。
- **两条 Harness 主线**：Coding Agent Harness 面向交互式会话；[Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md) 面向长期运行、持久化、恢复与远程执行。
- **评测与被测同仓**：`packages/evals` 直接使用真实 AgentSession，见 [Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)。

## Related

- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [AgentSession（Pi 的会话中枢）](../concepts/agent-session.md)
- [Durable Harness（持久化执行 Harness）](../concepts/durable-harness.md)
- [Agent Evals（Agent 行为评测）](../concepts/agent-evals.md)
- [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)
- [Thin Harness（薄 Harness × 独立工具层）](../concepts/thin-harness.md)

## 对应课程章节

- [13 · Multi-agent 协作（多智能体）](../../03-编排/13-多Agent协作.md)
