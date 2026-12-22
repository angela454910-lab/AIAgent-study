---
tags: [concept, harness, architecture, tool-design]
date: 2026-12-22
sources: 1
---

# Thin Harness（薄 Harness × 独立工具层）

[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md) 提出的架构主张：Harness 应退回薄层，只保留通用 Agent Loop、上下文调度与统一协议消费；凡是和具体业务域绑定的状态、防呆、异步托管与唤醒策略，都下沉到各自独立的工具/MCP 侧。

## "外重内轻"的弯路

- 许多生产级 Agent 团队的 Harness 越堆越重，核心循环被包得越来越死。
- 常见错误范式：Harness 退化成庞大的 `if / else` Prompt 拼接器——业务 A 拼一段规矩与状态，业务 B 再加分支；轮询脚本、审批拦截与唤醒状态机硬塞进主循环。
- 后果：每接一个新业务都要改主框架、回归测试、整体发版，测试集越做越大，技术债累积成泥团；基座模型每几个月升级，旧硬编排、强制提示与补偿分支很快变成限制新模型发挥的累赘。

## 根因与解法

**根因：定制化放错了位置。** 与业务域绑定的逻辑（当前状态、防踩坑规矩、哪个动作异步跑十分钟、哪类变化该叫醒 Agent）天生属于工具本身，不属于通用 Harness。

| 维度 | 传统重 Harness | 薄 Harness × 独立工具层 |
|---|---|---|
| Harness 管什么 | 庞大 if/else Prompt 拼接、业务状态注入、轮询脚本、特化工作流 | 通用 Agent Loop、上下文调度、统一工具/任务/事件协议消费 |
| 扩展性与侵入性 | 每接新场景改主框架、拉长测试集、全量发版 | 工具侧自由组合，按需挂载即生效、拔掉无残留 |
| 可维护性 | 主框架频繁变动，技术债累积 | 改动隔离在单个工具内部，主框架长期稳定 |
| 模型升级与复用 | 旧补丁变累赘；换宿主重写胶水 | 薄层直接吃模型红利；同一套工具跨 Agent、跨宿主复用 |

## 沙盒不是 Agent 本体

- **Agent Loop 就是 Agent Loop，沙盒只是 Agent Loop 上的一个工具。**
- 早期"Agent = 大模型 + 沙盒"有时代原因：当时工具生态少且粗糙，给一台沙盒写脚本/调命令行是补齐能力最快的方式；随着高频业务沉淀为专门 Agent 工具，工单流转、文档审阅、审批发布、跨系统核对等不需要每次开 Linux VM 跑 Shell。
- 需要写代码、解析 PDF、音视频处理时把沙盒作为工具挂上；不需要就不背这层负担。
- 行业实践：Anthropic Claude Managed Agents（2026-04）把沙盒、记忆、权限抽成独立云端托管资源；Stripe Minions（每周 1,300+ 无人值守 PR）把隔离开发机做成 10 秒热启动的可替换工具，而不是与主循环焊死。

## 为什么常驻型 / 个人 Agent 尤其需要它

- 场景开放、因人而异、不断长出新需求，开发者无法在主框架提前穷举所有业务分支。
- 长期在线，同时挂着十几个领域的持续状态、后台长任务与外部唤醒事件；只有把各领域记忆、审批规则、事件逻辑收进工具层，通用主框架才不会被撑爆。
- 旁证：Anthropic 工程师 William Hu《Building always-on agents》（2026-11）提炼常驻 Agent 五个原语——事件收件箱、定时器、持久记忆目录、权限与延迟工具调用（含环境外凭据代理与异步审批恢复）、对外消息发件箱——全部抽离在核心模型循环之外；Grok Bot 团队成员 @ericzakariasson（2026-12-02）也强调把限额、域名白名单、审批流和"直接告诉模型下一步怎么改的报错信息"写进 MCP 工具层。

## 边界：薄 Harness 仍保留通用呈现层

CLI 时代攒下的跨工具安检不应作废，它们不属于具体业务工具，而应下沉到薄 Harness 自己的通用呈现层统一兜底：拦截二进制乱码防止污染上下文、超大输出自动溢出落盘只给索引、永不静默吞掉 stderr、统一附带执行耗时等。

## Related

- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md)
- [Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)
- [Record System（工具层记录系统）](record-system.md)
- [Agent Harness（智能体工作空间）](agent-harness.md)
- [Agent Loop（证据驱动的循环）](agent-loop.md)
- [Pi（Agent 系统）](../entities/pi.md)
- [CLI 与 MCP：2026 年的路线与边界](../comparisons/cli-vs-mcp.md)

## 对应课程章节

- [10 · 工具使用与代码执行（Tool use：Function Calling / Code Execution / MCP）](../../03-编排/10-工具使用与代码执行.md)
