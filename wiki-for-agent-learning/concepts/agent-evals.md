---
tags: [concept, evals, testing, pi]
date: 2026-12-22
sources: 1
---

# Agent Evals（Agent 行为评测）

Pi v1.8 的评测体系是一套基于真实 Coding Agent 执行任务、由 Judge 评判结果、利用隔离环境与对照实验衡量 Agent 行为表现的系统。技术栈为 Vitest + vitest-evals，评测用例放在主仓库 `packages/evals`。见 [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)。

## 为什么放在主仓库

- 评测直接依赖被测对象（AgentSession、ModelRuntime、工具与配置）；
- 保证被测版本与评测版本一致；
- Agent 实现变化时可同步维护用例与评分规则。

## 三类评测任务

| 任务 | 环境 | 验证什么 |
|---|---|---|
| Host Smoke | 本机 Vitest | 模型接入、Harness 与评测链路能否正常跑通（如回答"法国首都是哪里"并检查 Paris、无错误、Token 记录合理） |
| Documentation Audit | 本机 | Agent 逐页检查文档描述与真实源码是否一致；结果分 `match / mismatch / inconclusive`，并检查是否真的读了文档与源码 |
| Documentation-lift Eval | Docker A/B 对照 | 提供文档是否能提高 Agent 完成任务的能力：控制组移除文档与默认 Prompt 中的文档路由，实验组保留 |

## 五步主流程

1. **用例定义**：`.eval.ts` / `.docs.eval.ts` 描述任务、可用工具与评分规则；场景与执行框架分离。
2. **Pi Coding Agent Harness**：创建真实 AgentSession、临时 `home/workspace/sessions`，执行任务并采集回答、Session、Token、工具调用、耗时与成本。
3. **执行层**：Host 评测或 Docker A/B 评测；A/B 计划为 `Case × Variant × Model × Run`，交错顺序抵消偏差；两组发现的案例集不一致就终止。
4. **Judge 评分**：不是全靠 LLM-as-a-Judge——Smoke 用确定性断言，Audit 用结构化提交+过程检查，Docs-lift 用 Structured Output Judge / Tool Call Judge 等。
5. **报告**：保存 `protocol.json`、`expected-runs.json`、`observations.jsonl`、`sessions/`、`report.json`、`report.txt`。

## 值得借鉴的严谨设计

- **每个任务单元一个全新 Docker 容器**：防止文件、配置、Session 污染，并用只读文件系统、非特权用户保护 Judge 逻辑不被模型读到（模型调用仍需访问 provider，并非完全断网）。
- **配对与 Blocked Pair**：同一 Case 两侧结果配对计算 Lift = 实验组通过率 − 控制组通过率；评分达到 1 才计入通过率；任一侧缺失/错误/未完成/未评分即标记 Blocked Pair，存在阻断就不发布该集合的总体通过率与 Lift。
- **同时记录成本类指标**：输入/输出 Token、工具调用次数、总耗时、估算费用与完整会话。

## 与 Loop 的关系

可把 Evals 看作 [Agent Loop（证据驱动的循环）](agent-loop.md) 中 L5 "改进循环"的证据来源：用真实行为而非单次回答质量来判断 Agent 是否可靠。注意 Pi 文章指出 `packages/evals` 目前没有为 [Durable Harness（持久化执行 Harness）](durable-harness.md) 建立独立的行为评测体系。

## Related

- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [Pi（Agent 系统）](../entities/pi.md)
- [Agent Loop（证据驱动的循环）](agent-loop.md)
- [Durable Harness（持久化执行 Harness）](durable-harness.md)

## 对应课程章节

- [11 · 反思与自我修正（Reflection）](../../03-编排/11-反思与自我修正.md)
- [15 · 评测与错误分析（Evaluating Agentic AI）](../../04-工程化/15-评测与错误分析.md)
