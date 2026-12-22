# AI Agent 开发 · 个人知识库

> 把学习过程中看到、问到、踩到的东西，沉淀成**能复习、能检索、能直接抄代码**的资料。
> 单篇结构固定：**TL;DR → 原理 → 最小可运行代码 → 失败模式 → 自检题**。

## 目录结构

```
AIAgent-study/
├── README.md
├── 00-模板/          单篇笔记模板
├── 01-地基/          Agent 本质、prompt 工程、结构化输出
├── 02-数据与记忆/    上下文工程、RAG、记忆管理、向量检索
├── 03-编排/          Workflow 边界、四种设计模式（工具/反思/规划/多Agent）、框架对比
├── 04-工程化/        评测（含 tracing）、成本延迟、安全
├── 05-实战/          项目记录与踩坑日志
└── wiki-for-agent-learning/  独立 wiki 知识库（原文 + 摘要 + 概念/对比页）
```

## 使用约定

| 场景 | 做法 |
| --- | --- |
| 贴课程笔记 / 文章 / 代码 | 提炼进对应目录下的主题文件；内容太杂就拆新文件 |
| 提问某个概念 | 讲清楚后，答案沉淀到最相关的文件，而不是留在聊天里 |
| 写自己的理解 | 追加到该篇末尾「我的理解 / 待确认」，方便日后对照纠错 |

状态标记：`⬜ 待写` `🟡 草稿` `✅ 可复习`

---

## 一、地基（不搞懂后面全是玄学）

- ✅ [01 · Agent 的本质：循环 + 工具 + 状态](01-地基/01-Agent的本质.md)
- ✅ [02 · Prompt 工程（角色 / 指令 / few-shot / 格式约束；工具描述也是 prompt）](01-地基/02-Prompt工程.md)
- ⬜ 03 · 结构化输出（JSON Schema、Pydantic、解析失败兜底）

## 二、数据与记忆

- ✅ [04 · 上下文工程（关键信息不遗漏且可找回 / 精简 / 命中缓存；延伸：上下文压缩四种做法）](02-数据与记忆/04-上下文工程.md)
- ⬜ 05 · RAG（切分、embedding、召回、rerank、评测）
- ✅ [06 · 记忆与状态（以 TRAE 本地记忆为例：四层文件 / session_memory 六字段 / 检索而非加载）](02-数据与记忆/06-记忆与状态.md)
- ⬜ 07 · 向量库与检索工程（选型、索引、混合检索）

## 三、编排

- ⬜ 08 · Workflow 与 Agent 的边界（什么时候不该用 Agent）
- ✅ [09 · Agent 的四种设计模式（总纲：Reflection / Tool use / Planning / Multi-agent）](03-编排/09-Agent的四种设计模式.md)
  - ✅ [10 · Tool use：工具使用与代码执行（function calling / code execution / 沙盒 / MCP·Skill·Plugin）](03-编排/10-工具使用与代码执行.md)
  - ✅ [11 · Reflection：反思与自我修正（few-shot / LLM 评审 / 外部反馈 + 反思本身的评估）](03-编排/11-反思与自我修正.md)
  - ✅ [12 · Planning & Execution：规划与执行（JSON 计划 / 代码执行 + 沙盒）](03-编排/12-规划.md)
  - ✅ [13 · Multi-agent 协作（线性流水线 / manager 编排 / 四种通信拓扑）](03-编排/13-多Agent协作.md)
- ⬜ 14 · 框架对比（LangGraph / LlamaIndex / OpenAI Agents SDK / CrewAI）

## 四、工程化（从 demo 到能用）

- ✅ [15 · 评测与错误分析（含可观测性/埋点：human / code / judge 三种手段 / trace 归因 / 组件级评估 / 改进组件）](04-工程化/15-评测与错误分析.md)
- ✅ [16 · 成本与延迟优化（步骤级 benchmark / 并行 / 换模型 / cost breakdown）](04-工程化/16-成本与延迟优化.md)
- ⬜ 17 · 安全（Prompt Injection、工具权限、沙箱）

## 五、实战

- ⬜ 90 · 项目记录与踩坑日志（按时间倒序）

---

## 学习路线建议

1. 先把 01–02 打通，能自己从零写一个带工具的循环，不依赖框架。
2. 再用 04–07 解决"模型不知道 / 记不住我的数据"（上下文 → RAG → 记忆 → 向量）。
3. 然后看 08–14 决定要不要上编排框架 —— **先能不用框架写出来，再决定用哪个框架**。
4. 工程化那几篇不是选修，是真的上线才暴露的问题；其中 15（评测）要早点建，因为它是所有优化的度量尺。

## 来源索引

| 来源 | 已沉淀到 |
| --- | --- |
| 吴恩达《Agentic AI》课程 | [09](03-编排/09-Agent的四种设计模式.md)（四种设计模式总纲）、[10](03-编排/10-工具使用与代码执行.md)（Tool use：工具调用与代码执行）、[11](03-编排/11-反思与自我修正.md)（Reflection：反思三条路径 + 反思评估）、[12](03-编排/12-规划.md)（Planning & Execution：JSON 计划 / 代码执行）、[13](03-编排/13-多Agent协作.md)（Multi-agent：线性流水线 / manager 编排 / 通信拓扑）、[15](04-工程化/15-评测与错误分析.md)（评估体系、rubric 二值打分、trace 归因与组件级评估）、[16](04-工程化/16-成本与延迟优化.md)（延迟与成本 benchmark）；任务适合度光谱补在 [01 §1.1](01-地基/01-Agent的本质.md) |
| 上下文工程学习笔记 | [04](02-数据与记忆/04-上下文工程.md)（三条原则：关键信息不遗漏且可找回 / 精简 / 命中缓存） |
| chengyongru《ok，这是我关于上下文压缩所知道的一切》（X，2026-12-16） | [04 §4](02-数据与记忆/04-上下文工程.md)（四种压缩做法、何时压缩、摘要质量三条兜底；另含与 Pi AgentSession 的对照） |
| TRAE 本地记忆机制实操（本机 `~/.trae-cn/memory/` 观察） | [06](02-数据与记忆/06-记忆与状态.md)（四层文件、session_memory 六字段与真实记录、记什么/不记什么、检索用法） |
| 4 篇 X 长文拆解（Mori 三层框架 / Pi 架构 / 上下文压缩 / MCP 工具设计） | [wiki-for-agent-learning/](wiki-for-agent-learning/README.md)（原文、摘要、概念与对比页） |

## Wiki 知识库

独立的来源驱动知识库见 [wiki-for-agent-learning/README.md](wiki-for-agent-learning/README.md)（保持独立目录，与课程章节互相链接）：

- 4 篇 X 长文原文与配图：[原文目录](wiki-for-agent-learning/README.md#原文目录)
- 综合脉络：[总览](wiki-for-agent-learning/overview.md)
- 主题索引：[概念](wiki-for-agent-learning/README.md#concepts)、[对比](wiki-for-agent-learning/README.md#comparisons)

各课程章节末尾的「延伸阅读（可参考 wiki 文档）」列出了对应主题的 wiki 页面。

## 我的理解 / 待确认

（放自己的话，用来暴露理解偏差）
