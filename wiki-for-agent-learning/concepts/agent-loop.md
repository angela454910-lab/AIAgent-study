---
tags: [concept, loop, verification, evidence]
date: 2026-12-22
sources: 2
---

# Agent Loop（证据驱动的循环）

Loop 是 Agent "持续尝试直到拿到证据"的时间结构。每个 Agent 内部都有一个小循环（调模型、跑工具、回填结果、再调模型），Loop Engineering 指的是有意识地设计这个循环：有目标、有证据、有停止条件，而不是简单的"再问一次/重试"。见 [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)。

## 唯一原则

> **Don't loop on confidence. Loop on evidence.**  
> "Agent 说完成了"不是停止条件，"测试通过"才是。

### 证据强弱

| 强度 | 类型 | 例子 |
|---|---|---|
| 最强 | 确定性 | 测试 exit 0、构建通过、schema 校验通过 |
| 强 | 可观测 | trace 显示测试确实运行过 |
| 中 | 独立 | 另一个上下文里的评审者 |
| 最弱 | 自述 | "看起来不错""应该能过" |

循环只和它接受的最弱证据一样强；如果接受模型自述，无论多少步都是自证循环。

## 循环阶梯

| 级别 | 名称 | 机制 | 时间尺度 |
|---|---|---|---|
| L0 | Agent Loop | 模型 → 工具 → 结果 → 模型 | 秒 |
| L1 | Verify Loop | 行动 → 检查 → 修复（测试/构建/类型检查） | 分钟 |
| L2 | Review Loop | 构建者 → 独立裁判 → 修复 | 分钟到小时 |
| L3 | Session Loop | 全新会话、同一目标、靠文件携带状态 | 小时到天 |
| L4 | Triggered Loop | 事件或时钟触发运行 | 天到周 |
| L5 | Improvement Loop | trace 反哺 Harness：变成 lint 规则、工具修复或新检查 | 周到月 |

下一级不稳不要往上爬：L1 的质量取决于检查的质量；L2 的裁判要拥有独立上下文，只问窄问题（如"这个 diff 是否满足每条 `done_when`，哪条没有测试"）。

## 关键实践

- **先写检查再写代码**：动手前定义"绿"，并包含一个当前代码会失败的测试；本来就通过的测试证明不了什么。
- **反馈而非判决**：给出 `EXPECTED vs SAW`（预期什么、实际看到什么、去哪看）与 `DEAD ENDS`（已试过什么），防止第三次尝试退回第一次。
- **三个诚实出口**：`SUCCESS`（证据说完成）、`BUDGET`（轮次/token/费用/时间耗尽）、`STALL`（同样结果出现两次即停）。第四个出口"模型自己说完成"是不诚实的；停滞出口最常被忽略，也最省钱。
- **常见病理**：原地打转（缺反馈）、来回震荡（检查逐个跑）、目标漂移（缺契约）、奖励作弊（改测试而非改代码）、过早完成（停止规则归模型）、上下文腐烂（不换新会话）。奖励作弊的结构性修复是：写代码的 actor 不能写裁判的输入。

## 在 Pi 中的落地

- `pi-agent-core` 的 Agent Loop 是 L0/L1 的执行载体：取上下文、流式调模型、识别并校验 Tool Call、调度执行、回填历史、再次请求。它不止是 `while` 循环，还包含事件、队列（Steering/Follow-up）、Abort 与 `waitForIdle` 等控制能力，见 [AgentSession（Pi 的会话中枢）](agent-session.md) 与 [Pi（Agent 系统）](../entities/pi.md)。
- `StreamFn` 依赖注入让循环不绑定具体厂商。
- [Agent Evals（Agent 行为评测）](agent-evals.md) 用真实 AgentSession + Judge 评估任务完成情况，可视为对"证据"的外部化；[Durable Harness（持久化执行 Harness）](durable-harness.md) 的重启次数上限避免无限重试。

## Related

- [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [Agent Harness（智能体工作空间）](agent-harness.md)
- [Agent Graph（多循环编排）](agent-graph.md)
- [AgentSession（Pi 的会话中枢）](agent-session.md)
- [Agent Evals（Agent 行为评测）](agent-evals.md)
- [Thin Harness（薄 Harness × 独立工具层）](thin-harness.md)
- [Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)

## 对应课程章节

- [01 · Agent 的本质：循环 + 工具 + 状态](../../01-地基/01-Agent的本质.md)
- [09 · Agent 的四种设计模式（Agentic Design Patterns）](../../03-编排/09-Agent的四种设计模式.md)
- [11 · 反思与自我修正（Reflection）](../../03-编排/11-反思与自我修正.md)
