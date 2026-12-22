---
tags: [concept, pi, durable-execution, orchestration]
date: 2026-12-22
sources: 1
---

# Durable Harness（持久化执行 Harness）

Durable Harness 是 Pi 仓库里独立于 Coding Agent 的第二套 Harness 主线：持久化管理 Agent 会话、任务、工具与执行状态，并支持中断恢复、扩展编排与远程执行。[Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 指出它面向的是长期运行、跨时间管理任务、崩溃恢复与远程执行场景。

## 四层结构

```text
p3 / p4            上层宿主应用（界面、Session Worker、工作区）
   ↑
pi-env             SSH 远程执行环境（RemoteExecutionEnv + 远程 Daemon）
   ↑
pi-durable         持久化 Harness：Conversations / Tasks / Tools / Extensions / Hooks / Compaction / Storage
   ↑
底层五包           chord、pi-ai、pi-codemode、pi-schema、pi-telemetry
```

- **底层五包**：`chord` 提供可取消执行上下文、增量状态、观察机制与存储底座；`pi-ai` 模型接入；`pi-codemode` 沙箱组合调用（含调用日志，重启后回放已完成结果）；`pi-schema` 边界校验；`pi-telemetry` 可选观测。
- **pi-env**：定义统一 `ExecutionEnv` 接口（文件、Shell、输出流/超时、文件监视、PTY）；本地直接执行，远程经 Connection → SSH → 远程 Rust Daemon（请求编号、心跳、取消、分块传输、按内容哈希复用）。**pi-durable 只记录执行意图和结果，pi-env 只负责执行。**

## pi-durable 的两个引擎

1. **持久化内核**：串行变更线 + 事务。先在内存形成待写状态 → 多个逻辑事务合并成一次底层写入 → **存储确认成功后**才更新内存并通知观察者。保证事务整体成功/失败；流式文本和实时工具输出走延迟提交（约 1 秒批量写盘），崩溃最多丢显示进度。
2. **Agent 编排层**：决定当前该模型推理、工具执行、等待还是压缩。

## 核心机制

- **Conversation + Submission + 队列**：对话是不可变追加记录；Submission 是一次工作提交的生命周期（先进 Inbox，在合适边界加入上下文）；Steer 在工具轮次结束后加入当前运行，Follow-up 等当前运行完成再启动下一轮。
- **Scheduler + Task 状态机**：Task 保存类型、输入、当前阶段、检查点与所有权；调度器只判断哪些任务可以运行，真正的模型请求与工具执行在变更线之外。启动时扫描未完成任务，把崩溃前运行中的恢复为待运行并增加重启次数，达上限停止，避免无限崩溃重试。
- **GenerationTask**：一次 Agent 运行，分阶段保存检查点；发起工具调用后进入等待，Worker 可释放；工具全部完成后唤醒。**模型不是常驻循环，而是由持久任务每轮重新驱动。**
- **ToolTask 与重放策略**：执行前先把最终参数与执行策略写入检查点（"已决定执行"）；恢复时，工具声明可安全重复才重跑，没声明则不猜，返回"可能已部分执行但结果未保存"的中断结果。
- **Extensions / Hooks**：扩展可加工具、Prompt 区域、持久任务与钩子；人工审批可变成持久任务，等待时释放进程，批准信号唤醒继续。Hook 运行在请求前、工具前后、模型响应后、运行结束后。
- **Compaction**：追加压缩记录，指定第一条需原样保留的对话；旧记录仍在存储中，只是不进模型上下文。
- **UI 状态与模型状态分开**：运行中的部分文本、工具进度写入实时状态文档，只驱动界面，不进上下文。

## 四条流

- **控制流**：提交 → 保存输入与 GenerationTask → Scheduler 选任务 → 模型/工具 → 结算。
- **数据流**：用户输入、模型回答、工具结果进入 Conversation；每次请求前构造上下文；Compaction 控制规模。
- **状态流**：任务阶段变化 → 事务修改 → 合并写盘 → 存储确认 → 发布内存/UI。
- **执行流**：ToolTask → 获取 ExecutionEnv → 本地或 RemoteExecutionEnv → SSH → 远程 Daemon。

## Related

- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [Pi（Agent 系统）](../entities/pi.md)
- [Agent Graph（多循环编排）](agent-graph.md)
- [Agent Harness（智能体工作空间）](agent-harness.md)
- [AgentSession（Pi 的会话中枢）](agent-session.md)
- [Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)
- [Thin Harness（薄 Harness × 独立工具层）](thin-harness.md)

## 对应课程章节

- [13 · Multi-agent 协作（多智能体）](../../03-编排/13-多Agent协作.md)
