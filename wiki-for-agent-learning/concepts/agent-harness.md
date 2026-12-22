---
tags: [concept, harness, agent-engineering]
date: 2026-12-22
sources: 2
---

# Agent Harness（智能体工作空间）

Harness 是模型之外让 Agent 能做真实工作的一切。[Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md) 给了一个简洁的判定方法：**把模型从架构图里删掉，剩下的就是 Harness**——提示词、工具、文件、记忆、权限、沙箱、日志。同一个模型放在聊天框里只能给建议，放进带终端、测试、项目记忆和权限的仓库里才能交付修复。

## 核心职责（Mori 的六件事）

1. **契约（Contract）**：动手前把请求变成有终点线的任务，`done_when` 是最关键的字段；否则 Agent 会悄悄解决一个更简单的版本然后宣布完成。
2. **地图，不是手册**：根目录放一屏能看完的 `AGENTS.md` 指向文档位置，按需展开；上下文是注意力预算，不是存储。
3. **窄工具**：每个工具有清晰输入、可预期的短输出、显式失败状态与权限级别；十个窄工具胜过四十个重叠工具。
4. **对话外的记忆**：决策、死路、未决风险写进文件与提交（如 `PROGRESS.md`）；上下文是内存，文件是硬盘，这样能扛住崩溃、重置与交接。
5. **墙，不是愿望**："请不要动 migrations"是愿望，收回权限才是墙；模型只能提议动作，由模型之外的系统决定是否执行。
6. **追踪（Traces）**：每次运行留下 5 分钟能读懂的记录（上下文、工具调用、改动、测试、重试、成本）；有 trace 的失败才是下一次修复的输入。

## 两条衍生原则

- **重要规则写两遍**：一遍作为给 Agent 读的指南（解释原因），一遍作为它绕不过去的检查（CI/lint/权限）。
- **Harness 会腐烂**：每条规则都是针对旧模型的弱点加的，模型升级后要做衰减检查——问清这条规则当初防什么弱点，删掉重跑测试任务，一样好就删、变差就留并记录原因。

## Harness 要薄：业务复杂度进工具层

[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md) 从架构边界补充了一条：凡是与具体业务域绑定的状态、防呆规矩、异步托管与唤醒策略，应下沉到工具/MCP 侧；Harness 只保留通用 Agent Loop、上下文调度、统一协议消费与跨工具的通用呈现层安检。否则 Harness 会退化成 `if / else` Prompt 拼接器（"外重内轻"），测试集膨胀、模型升级后旧编排变累赘。详见 [Thin Harness（薄 Harness × 独立工具层）](thin-harness.md)、[Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)。

## 在 Pi 中的落地

[Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md) 中，`pi-coding-agent` 承担了 Harness 本体的角色：系统提示、上下文资源、工具集、扩展、会话存储、设置与信任都由它装配；[AgentSession（Pi 的会话中枢）](agent-session.md) 是具体的中枢。五个配套能力包（UI、MCP、沙箱、Schema、遥测）通过接口接入，不改变主链路控制流。[Durable Harness（持久化执行 Harness）](durable-harness.md) 则把 Harness 扩展到长期运行与远程执行场景。

## 与 Loop、Graph 的关系

Harness 回答"它能干活吗"；[Agent Loop（证据驱动的循环）](agent-loop.md) 回答"它证明了吗"；[Agent Graph（多循环编排）](agent-graph.md) 回答"接下来发生什么"。三者嵌套而非并列。映射对照见 [Harness / Loop / Graph 与 Pi 模块的对应](../comparisons/harness-loop-graph-vs-pi.md)。

## Related

- [Mori：Harness, Loop and Graph](../sources/mori-harness-loop-graph.md)
- [Pi v1.8 架构设计：从零理解一个 Agent Harness](../sources/pi-architecture-harness.md)
- [Agent Loop（证据驱动的循环）](agent-loop.md)
- [Agent Graph（多循环编排）](agent-graph.md)
- [AgentSession（Pi 的会话中枢）](agent-session.md)
- [Pi（Agent 系统）](../entities/pi.md)
- [Thin Harness（薄 Harness × 独立工具层）](thin-harness.md)
- [Agent Tool Design（面向 Agent 的工具设计）](agent-tool-design.md)
- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md)

## 对应课程章节

- [01 · Agent 的本质：循环 + 工具 + 状态](../../01-地基/01-Agent的本质.md)
- [02 · Prompt 工程（Prompt Engineering）](../../01-地基/02-Prompt工程.md)
