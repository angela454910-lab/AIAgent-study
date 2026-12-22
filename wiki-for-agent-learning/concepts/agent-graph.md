---
tags: [concept, graph, orchestration]
date: 2026-12-22
sources: 2
---

# Agent Graph（多循环编排）

Graph 是多个循环互相交接工作时采用的路线结构。**循环只是"一个节点加一条回到自己的箭头"的图**；当任务需要多个步骤/多个循环协作时，才需要 Graph。见 [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)。

## 五个组成部分

- **Node**：一个有边界的工作（如 reproduce、fix、verify）
- **Edge**：真实依赖，前一个输出喂给后一个输入
- **State**：节点间存活的数据（issue、plan、attempts、verdicts）
- **Router**：选择下一条边，可以是代码或模型，读取状态
- **Gate**：需要证据才能通过的边（测试通过、人签字）

## 四种形状

| 形状 | 结构 | 适用场景 |
|---|---|---|
| Chain | A → B → C | 后一步需要前一步输出 |
| Router | A → (B \| C \| D) | 不同输入走不同路径 |
| Fan-out / Join | A → (B, C, D) → E | 独立工作并行，之后合并 |
| Cycle | A → B → 检查 → A | 重复直到条件成立（需设上限） |

## 关键原则

1. **早启动测试**：对每条箭头问"如果 B 在 A 完成前开始，会坏什么？"答案是"不会"就删掉箭头并行跑——很多箭头只是习惯而非依赖。
2. **边是契约**：弱图传自由文本让下一个节点猜；强图传类型化对象并在代码中校验（如缺 `done_when` 的契约在花 token 前就失败）。**管道用代码，判断用模型**。
3. **每个 fan-out 都要有 join 规则**：`ALL`（全部通过）、`ANY`（第一个好结果胜出）、`QUORUM`（K of N 同意）、`SETTLED`（保留所有已返回结果，记录缺口）。
4. **副作用放在暂停之后**：运行久了必然被打断（崩溃、限流、人工审批），恢复时被中断步骤通常从头重跑；应写成 `pause → open_pr` 或幂等的 `open_pr_if_missing`，避免暂停前副作用执行两次。
5. **四刀**：
   - 按故障点拆分：故障原因不同的拆成两个节点，总是一起坏的合成一个；
   - 每个 worker 独立上下文：共用上下文等于一个 Agent 戴四顶帽子，第一个观点会成为所有人的观点；
   - 答案不变的用代码：合并、排序、去重、计数用普通函数，零 token；
   - 冻结已通过的输出：节点过闸后输出只读，失败只重跑该节点。
6. **按撤销代价设关卡**：一键撤销（文档、测试、单函数）绿灯即发；可清理撤销（共享 helper、auth、schema）绿灯 + trace + 第二意见；不可撤销（迁移、删除、发邮件、花钱）人签字。

## 在 Pi 中的映射

[Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 中，[Durable Harness（持久化执行 Harness）](durable-harness.md) 的持久 Task 状态机、Scheduler、依赖唤醒与重放策略，是把多任务编排做成可持久化、可恢复的工程形态；不过 Pi 文章把 Durable 定位为面向长期运行/远程执行的独立主线，而非交互式 Coding Agent 的 Graph 层。逐项对照见 [Harness / Loop / Graph 与 Pi 模块的对应](../comparisons/harness-loop-graph-vs-pi.md)。

## Related

- [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)
- [Agent Loop（证据驱动的循环）](agent-loop.md)
- [Agent Harness（智能体工作空间）](agent-harness.md)
- [Durable Harness（持久化执行 Harness）](durable-harness.md)
- [Harness / Loop / Graph 与 Pi 模块的对应](../comparisons/harness-loop-graph-vs-pi.md)

## 对应课程章节

- [09 · Agent 的四种设计模式（Agentic Design Patterns）](../../03-编排/09-Agent的四种设计模式.md)
- [12 · Planning & Execution（规划与执行）](../../03-编排/12-规划.md)
- [13 · Multi-agent 协作（多智能体）](../../03-编排/13-多Agent协作.md)
