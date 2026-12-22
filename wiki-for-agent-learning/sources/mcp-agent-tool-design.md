---
tags: [source, mcp, tool-design, harness, events]
date: 2026-12-22
sources: 1
---

# 从 CLI 回到 MCP：今天我们该如何为 Agent 设计工具

原文：[raw/mcp-agent-tool-design.md](../raw/mcp-agent-tool-design.md)  
作者：yan5xu（@yan5xu）· 发布：2026-12-21 · [原帖](https://x.com/yan5xu/status/2134976432480944478) · [原文](https://x.com/i/article/2134962092793114624)

## 一句话总结

CLI 与 MCP 不是二选一；早期 MCP 效果差是因为砍掉了"App 层"、把确定性工作甩给模型注意力。合格的 Agent 工具应补齐**做（Tools/Tasks/Elicitation + `<hint>`）、存（Record System）、推（Events）**三大支柱，并让 Harness 退回薄层。

## 核心要点

1. **不是路线之争，而是工具设计问题。** 2026 年初 CLI 热潮（Peter Steinberger "Screw MCPs"、Karpathy "Build. For. Agents."、《MCP is dead. Long live the CLI》）之后，年底 MCP 反而被大厂持续押注（Atlassian Jira MCP v2、Google Workspace MCP Server、Salesforce 只暴露 5 个工具接 28,000+ 接口）。对比见 [CLI 与 MCP：2026 年的路线与边界](../comparisons/cli-vs-mcp.md)。
2. **早期 MCP 为什么差。** 表层是工具太多、占上下文、拖垮缓存；更深层是**缺少 App / UI 层**：把后端 OpenAPI 的 CRUD 接口 1:1 转成工具，等于砍掉了产品经理与前端团队打磨的交互层。五类本该由确定性代码完成的工作被甩给模型：探路、扫读、拼装与防呆、状态判断与纠偏、轮询盯防。
3. **CLI 受捧的原因与局限。** 沙盒是一台完整电脑，继承几十年 CLI 工具生态，还能写脚本调 API；模型预训练见过大量命令行与代码数据。但 CLI 是 request-response，接不住异步长任务、多步状态流转、人机交互、反向触发；MCP 2026-07-28 新规范转向无状态架构，并把 Tasks、Elicitation、Events 纳入官方扩展。
4. **三大支柱。** 做：意图级动作、异步任务托管、原位审批与凭据隔离、动态 `<hint>`；存：每个工具自带 100% 保真 Record System、LOD 分层披露、共享工具层 Memory；推：源头降噪、边沿触发、因果自包含事件 + 游标续传、自动退订。详见 [Agent Tool Design（面向 Agent 的工具设计）](../concepts/agent-tool-design.md) 与 [Record System（工具层记录系统）](../concepts/record-system.md)。
5. **外重内轻是弯路，Harness 应退回薄层。** 把业务状态、防呆规矩、轮询脚本塞进 Harness 会退化成 if/else Prompt 拼接器，测试集膨胀、模型升级后变累赘；定制化应下沉到工具侧。沙盒不是 Agent 本体，只是 Agent Loop 上的一个工具。详见 [Thin Harness（薄 Harness × 独立工具层）](../concepts/thin-harness.md)。
6. **五模块范式与两档演进。** 视图与记忆入口、动作与安全边界、动态引导轨、记录与读取层、事件与异常感知层；外部裸 API 补"影子账本"和"合成事件探针"；从轻装外挂（宿主侧三件套）演进到原生内聚 MCP Server。
7. **五把自检尺子**：底账保真吗？开局还要探路吗？动作顺手且安全吗？靠推送还是靠轮询？改不动的外部系统装进外壳了吗？

## 关键论断

- "软件的使用主体从人换成了 Agent，但产品经理和前端团队原来干的那份活，并不会跟着消失。"
- 判断工具设计好坏的指标：探路、扫读、拼装防呆、状态校验、轮询盯防这些确定性工作，是在工具代码里跑，还是在模型注意力里跑？
- "Agent Loop 就是 Agent Loop，沙盒只是 Agent Loop 上的一个工具。"
- "业务记忆不该拴在单个 Agent 的私有会话里，Record System 本质上就是共享的工具层 Memory。"
- "事件设计的核心不是'多发'，而是'源头降噪'。"
- "与其把几十条规矩提前塞进头部赌模型一直记住，不如在踩到边界的那一刻，把指引放在最接近决策点的工具返回尾部。"

## 开放问题

- **工具发现召回率（Tool Discovery Recall）**：工具定义从请求头部移走后，工具服务涨到几十上百个时，模型如何准确想起"我手里有一个刚好能干这件事的工具"？语义检索有召回盲区，常驻摘要又会膨胀，作者本人也尚未想透。
- 薄 Harness 内部如何切分执行体边界、事件路由与跨任务上下文（作者预告下一篇）。
- Record System 的完整演进、沙盒是否必需、人机交互审批流设计，作者均预告另文展开。
- 文中厂商数据（调用量、Token 节省、失败率等）均为作者引用的官方口径或当时案例，具时效性。

## Related

- [Agent Tool Design（面向 Agent 的工具设计）](../concepts/agent-tool-design.md)
- [Record System（工具层记录系统）](../concepts/record-system.md)
- [Thin Harness（薄 Harness × 独立工具层）](../concepts/thin-harness.md)
- [CLI 与 MCP：2026 年的路线与边界](../comparisons/cli-vs-mcp.md)
- [KV Cache 与前缀缓存](../concepts/kv-cache-prefix-caching.md)
- [Agent Harness（智能体工作空间）](../concepts/agent-harness.md)

## 对应课程章节

- [10 · 工具使用与代码执行（Tool use：Function Calling / Code Execution / MCP）](../../03-编排/10-工具使用与代码执行.md)
