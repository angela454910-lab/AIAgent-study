---
tags: [comparison, cli, mcp, tool-design]
date: 2026-12-22
sources: 1
---

# CLI 与 MCP：2026 年的路线与边界

[从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md) 回顾 2026 年"CLI 替代 MCP"的热潮后指出：这也许不是二选一的路线之争，真正的问题是**如何给 Agent 设计工具**（见 [Agent Tool Design（面向 Agent 的工具设计）](../concepts/agent-tool-design.md)）。

## 时间线（据原文）

- **2026-02**：OpenClaw 创始人 Peter Steinberger 在 Lex Fridman 播客称"每个 MCP 都会是更好的 CLI"；Karpathy 发帖称 CLI 是 Agent 最顺手的工具界面，"It's 2026. Build. For. Agents."；《MCP is dead. Long live the CLI》登上 Hacker News 447 分。
- **2026 年内 CLI 落地**：微软 Playwright CLI（1 月底，官方称 CLI + Skills 比传统 MCP 更省 Token）、Cloudflare `cf`（9 月）、钉钉/企业微信/腾讯会议/知乎等官方 CLI。
- **2026 年底 MCP 反被加注**：Atlassian Jira MCP v2（10 月底，按任务而非接口重构，工作日调用 1,500 万+、月活近 200 万、自 3 月涨 8 倍）、Google Workspace MCP Server（11-24，12-18 扩充 Tasks/Chat）、Salesforce MCP Server（12 月初，5 个工具接 28,000+ 接口）。
- **2026-07-28 MCP 新规范**：全面转向无状态架构，把异步长任务（Tasks）、多轮人机交互（Elicitation）、独立事件推送（Events）纳入官方标准扩展。

## 对比

| 维度 | CLI | MCP |
|---|---|---|
| 核心优势 | 沙盒是完整电脑，继承几十年 CLI 工具生态；可写脚本调 API，沙盒 + bash 曾成 MCP 超集；模型预训练见过海量命令行与代码，操作熟练；沙盒易搭 RL 训练场 | 标准协议把逐个硬集成变成插拔式生态；新版原生支持 Tasks / Elicitation / Events；跨宿主、跨团队复用 |
| 主要局限 | 本质是 request-response：接不住异步长任务、多步状态流转、人机交互、反向触发；若无通用呈现层，大输出/乱码会污染上下文 | 早期实现粗糙：全量接口塞进 tool schema，占上下文、分散注意力、破坏缓存；协议本身不提供业务语义与 App 层体验 |
| 缓存/上下文 | 工具经命令行按需调用，不必把所有 schema 摆在请求头部 | 早期工具 schema 位于请求头部，改 schema 会破坏 [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)；新版通过精简目录 + 动态发现缓解，但引入工具发现召回率问题 |
| 适合场景 | 沙盒内代码/文件处理、通用终端工具链、快速探索 | 业务系统接入、跨 Agent 复用的能力、需要异步任务/审批/事件的生产级工具 |

## 真正的判断标准

不在"选 CLI 还是 MCP"，而在工具是否具备 [Agent Tool Design（面向 Agent 的工具设计）](../concepts/agent-tool-design.md) 的三大支柱（做、存、推）与五模块范式，以及 Harness 是否保持 [Thin Harness（薄 Harness × 独立工具层）](../concepts/thin-harness.md)：把业务复杂度移进工具侧，让主框架只做通用循环与协议消费。

## Related

- [从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具](../sources/mcp-agent-tool-design.md)
- [Agent Tool Design（面向 Agent 的工具设计）](../concepts/agent-tool-design.md)
- [Thin Harness（薄 Harness × 独立工具层）](../concepts/thin-harness.md)
- [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)
- [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)

## 对应课程章节

- [10 · 工具使用与代码执行（Tool use：Function Calling / Code Execution / MCP）](../../03-编排/10-工具使用与代码执行.md)
