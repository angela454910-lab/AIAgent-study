---
tags: [source, agent-engineering, harness, loop, graph]
date: 2026-12-22
sources: 1
---

# Mori：Harness, Loop and Graph

原文：[raw/mori-harness-loop-graph.md](../raw/mori-harness-loop-graph.md)  
作者：Mori（@0xjmori）· 发布：2026-12-12 · [原帖](https://x.com/0xjmori/status/2131733742292963674) · [原文](https://x.com/i/article/2131656733340688384)

## 一句话总结

Agent 干不完活，通常不是模型不够聪明，而是模型外面缺了三层：**Harness（空间）、Loop（时间）、Graph（路线）**；排错时按顺序问三个问题，第一个答"否"的就是该修的那层。

## 核心要点

1. **三层嵌套与三个问题。** 模型在循环里跑，循环是图的一个节点，图在 Harness 里运行。三层分别回答：Harness —— 它能干活吗？Loop —— 它证明了吗？Graph —— 接下来发生什么？详见 [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)、[Agent Loop（证据驱动的循环）](../concepts/agent-loop.md)、[Agent Graph（多循环编排）](../concepts/agent-graph.md)。
2. **Harness 的六件事。** 契约（`done_when` 是核心字段）、地图而非手册（上下文是注意力预算）、窄工具（清晰输入/短输出/失败状态/权限）、对话外的记忆（文件是硬盘）、墙而非愿望（权限而非提示词）、追踪（5 分钟能读懂的 trace）。另外两条原则：**重要规则写两遍**（指南 + 机器检查）；**Harness 会腐烂**（模型升级后做衰减检查）。
3. **Loop 的唯一原则：凭证据，不凭自信。** "Agent 说完成了"不是停止条件。证据强度从高到低：确定性检查 > 可观测 > 独立评审 > 自述。循环阶梯 L0（模型自带循环）到 L5（把反复失败升级为 Harness 改动），下一级不稳不要往上爬。
4. **先写检查再写代码。** 动手前定义"什么叫绿"，并包含一个当前代码会失败的测试；写不出检查说明还没理解任务。反馈要包含 `EXPECTED vs SAW` 与 `DEAD ENDS`，而不是只说"红了"。
5. **三个诚实出口。** `SUCCESS`（证据说完成）、`BUDGET`（预算耗尽）、`STALL`（两轮结果相同即停）。最常见的病理包括原地打转、震荡、目标漂移、奖励作弊（改测试而非改代码）、过早宣布完成、上下文腐烂；结构性修复是 actor 不能写裁判的输入。
6. **Graph 是多个循环之间的交接。** 五要素：节点、边、状态、路由、关卡；四种形状：Chain、Router、Fan-out/Join、Cycle。关键原则：早启动测试（删掉伪依赖）、边是契约（类型化对象）、每个 fan-out 都要有 join 规则、副作用放在暂停之后、四刀（按故障拆分/独立上下文/不变答案用代码/冻结已通过输出）、按撤销代价设关卡。
7. **排错与落地。** 文末给出"症状 → 修哪层"诊断表（没有 prompt 这一行）、四步落地法（契约+地图 → 失败测试+三出口 → 权限墙+状态文件+trace → 才画图）、五个致命错误（先画图、同模型写和评、把"继续试"当循环、Harness 当杂物抽屉、怪模型）以及完整 checklist。

## 关键论断

- "Don't loop on confidence. Loop on evidence."
- "Context is not storage, it's an attention budget."
- "Code for plumbing. Model for judgment."
- "A loop can fix the work. It can't fix the question."
- "Harness makes the agent capable. The loop makes it honest. The graph makes it organized."

## 开放问题

- 文章是方法论，没有给出实现代码；`done_when` 的覆盖度、L2 评审成本、检查本身的质量如何量化均未展开。
- "什么时候值得从单循环升级到 Graph"只给出定性判断（until the work forces you），缺少可操作阈值。
- 衰减检查（decay check）如何低成本地纳入日常流程，文中只给原则。

## Related

- [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)
- [Agent Loop（证据驱动的循环）](../concepts/agent-loop.md)
- [Agent Graph（多循环编排）](../concepts/agent-graph.md)
- [Harness / Loop / Graph 与 Pi 模块的对应](../comparisons/harness-loop-graph-vs-pi.md)

## 对应课程章节

- [01 · Agent 的本质：循环 + 工具 + 状态](../../01-地基/01-Agent的本质.md)
