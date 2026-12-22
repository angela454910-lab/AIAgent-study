# 13 · Multi-agent 协作（多智能体）

> 四种设计模式之四，总纲见 [09 篇](09-Agent的四种设计模式.md)。
> 本篇整理吴恩达课程里的两个示例（营销团队线性流水线、manager 编排团队）和四种常见通信拓扑。

## TL;DR

1. **多智能体的核心好处：一个 agent 只专注一件事**。每个 agent 的 prompt 更短、工具更少、职责单一，也更容易单独评估和替换。
2. **组织方式一：线性流水线**（handoff 链）——每个 agent 把结果交给下一个，最后由 writer 产出报告。简单、可预测，但上游错了会一路传下去。
3. **组织方式二：manager 编排**——由一个单独的 LLM 做 manager：先出计划，再按计划把任务派给 researcher / graphic designer / writer，最后自己 review。
   - 它其实就是 [12 篇](12-规划.md) 的 Planning，只是把"工具清单"换成"**agent 清单**"；manager 也是四个 agent 之一。
4. **通信拓扑有四种**：线性链 → manager 单层层级（hub）→ 更深层级 → all-to-all。**越往后越复杂、越难预测**（消息数、终止条件、成本都上去了）。
5. 最难的仍然是控制：先问"单 agent + 工具能不能做"，不够再拆；拆了就要给每个 agent 明确的输入输出和交接内容。

---

## 1. 是什么：为什么拆成多个 agent

| 单个 agent 全包 | 拆成多个 agent |
| --- | --- |
| 一个 prompt 里塞"研究 + 设计 + 写作"多个角色 | 每个 agent 一个角色、一段短 prompt |
| 工具集混杂（研究要搜索、设计要画图、写作要排版） | 每个 agent 只带自己那几个工具 |
| 上下文越来越长，注意力被稀释（见 [04 篇](../02-数据与记忆/04-上下文工程.md)） | 每个子 agent 的上下文独立、干净 |
| 改一处可能影响全局 | 可单独评估/替换某个 agent（见 [15 篇组件级评估](../04-工程化/15-评测与错误分析.md)） |

课程旁白那句很直白：**"你可以一次只专注于一件事"**——分工让每个 agent 的工作变窄、变简单。

代价也来自同一个动作：**agent 之间要通信**——传什么、传多少、传错了怎么办；链路上的错误会传播，调试从"看一条 trace"变成"看多条 trace"。

---

## 2. 方式一：线性流水线（linear plan）

课程示例：*Create a summer marketing campaign for sunglasses*

```
用户需求
  │
  ▼
researcher ──► research（当前墨镜趋势、竞品情况…）
  │
  ▼
graphic_designer ──► research, visualizations, artworks（5 张数据可视化 + 5 个插画方案）
  │
  ▼
writer ──► Final report
```

- **单向、无反馈**：每个 agent 的输出就是下一个 agent 的输入；
- **最后由 writer 给出结果**（报告）；
- 结构最容易理解、最容易预测，也最容易排错（哪步不对就看哪步的产出）。

```python
def run_linear(task: str, chain: list) -> str:
    """chain: [(name, agent_fn), ...]，每个 agent 只看到任务 + 上一步交付物"""
    artifact = task
    for name, agent_fn in chain:
        artifact = agent_fn(name=name, task=task, input=artifact)
    return artifact
```

典型的"流水线"问题：如果 researcher 一上来方向就错了，后面所有 agent 都在错误基础上继续做（对应 [12 篇](12-规划.md) 说的"忠实执行错误计划"）。

---

## 3. 方式二：manager 编排（Planning with multiple agents）

### 3.1 课程示例：市场经理

**System prompt（manager 的提示词）**：

```
You are a marketing manager and have the following team of agents to work with:
{description of agents}

Return a step-by-step plan to carry out the user's request.
```

**团队（Agents）**：`researcher`、`graphic_designer`、`writer`

**用户请求**（同一句）：*Create a summer marketing campaign for sunglasses*

**manager 出的计划**：

```
1. Ask researcher to research current sunglasses trends
2. Ask graphic designer to create ad images
3. Ask writer to create report
4. Review report
```

**执行链**（和第 12 篇的 Planning 执行一模一样，只是"工具"换成了"agent"）：

```
Step 1 text ──────────────────────────────→ researcher
Step 1 output + Step 2 text ──────────────→ graphic designer
Step 2 output + Step 3 text ──────────────→ writer
（Step 4：manager 自己 review report）
```

课程旁白：「这样就变成了一个由四个 agent 组成的集合」——**manager 本身也是一个 agent**，它干两件事：**调度**（把任务派给谁）和**验收**（review 结果）。

### 3.2 和第 12 篇 Planning 是同一个模式

| | Planning with tools（12 篇） | Planning with agents（本篇） |
| --- | --- | --- |
| 计划里的"可调用对象" | 工具（函数） | **agent**（有自己提示词和循环的智能体） |
| 系统提示词 | `You have access to the following tools ...` | `You are a marketing manager and have the following team of agents ...` |
| 计划格式 | 步骤文本 / JSON，点名工具 | 步骤文本 / JSON，**点名 agent** |
| 执行 | 宿主调工具 / 执行 agent 把步骤转成调用 | manager 把「上一步输出 + 步骤」发给对应 agent |
| 计划出错 | 工具错、参数错 | **更多**：派错人、生的活没人接、两个 agent 职责重叠 |

> 所以 manager 模式完全可以沿用 12 篇的工具：JSON 计划（`agent` 字段替换 `tool` 字段）、`validate_plan` 校验 agent 名是否存在、`resolve_refs` 处理"上一步输出"。

---

## 4. 通信模式（拓扑）

### 4.1 课程给的四种

| 模式 | 长什么样 | 特点 | 课程态度 |
| --- | --- | --- | --- |
| **① 线性链**（linear） | A → B → C → writer | 单向、可预测、排错简单；没有回头路 | 最简单 |
| **② manager 单层层级**（single-level hierarchy / hub-and-spoke） | manager 在中间，**双向**连 researcher / graphic designer / writer | 有人统一协调；通信只走 manager | 常用 |
| **③ 更深层级**（deeper hierarchy） | manager → researcher / graphic designer / writer；researcher → web researcher、fact checker；writer → style writer、citation checker | 每个子专家只面向上级；层级越深、链路越长 | 更复杂 |
| **④ all-to-all**（网状） | manager、researcher、graphic designer、writer 两两互相能通信 | 信息最自由、最灵活，但**没人负责终止**，也最难预测 | 最难控 |

**① 线性链**：单向、无分支、无回头路

```mermaid
flowchart LR
    A[researcher] --> B[graphic designer] --> C[writer]
```

**② manager 单层层级（hub）**：双向通信，只走 manager

```mermaid
flowchart TD
    M[manager] <--> R[researcher]
    M <--> G[graphic designer]
    M <--> W[writer]
```

**③ 更深层级**：子专家只面向上级，链路变长

```mermaid
flowchart TD
    M[manager] --> R[researcher]
    M --> G[graphic designer]
    M --> W[writer]
    R --> WR[web researcher]
    R --> FC[fact checker]
    W --> SW[style writer]
    W --> CC[citation checker]
```

**④ all-to-all（网状）**：四个节点两两相连，谁都可能发起

```mermaid
flowchart TD
    M[manager] <--> R[researcher]
    M <--> G[graphic designer]
    M <--> W[writer]
    R <--> G
    R <--> W
    G <--> W
```

### 4.2 为什么越往后越难控制

| 维度 | 线性 / hub | 更深层级 | all-to-all |
| --- | --- | --- | --- |
| 通信边数 | n-1 或 2n | 更多 | n(n-1) 条有向边 |
| 谁决定下一步 | 固定 / manager | 上级逐层派活 | **到处都可能发起** |
| 终止条件 | 执行到最后一步 | 每一层各自结束 | 没人天然负责收尾 → 必须人为设终止或轮数上限 |
| 排错 | 看一条链 | 看树 | 看一张网，消息顺序都不唯一 |
| 成本 | 可估算 | 中等 | 最高（每个 agent 都要跟多个同伴来往） |

课程对 all-to-all 那句话：**"在这个模式里，每个人都被允许跟任何人说话"**——听起来自由，实际意味着**行为空间最大、最难预测**。这正是 09 篇那句话的具体表现：**多智能体更难控制**。

---

## 5. 最小可运行代码

```python
# 方式二：manager 出计划 + 派活 + 汇总（对应截图 2 / 3）
def run_team(request: str, llm, agents: dict, max_steps: int = 6) -> str:
    """
    agents: {"researcher": fn(task, context) -> str, ...}
    每个子 agent 只收到「本步任务 + 前面产出的交付物」，不收到完整对话
    """
    names = ", ".join(agents)
    plan = llm(
        f"你是市场经理，团队有这些 agent：{names}。\n"
        f'返回 JSON 计划：{{"plan": [{{"step": 1, "agent": "...", "task": "..."}}]}}\n'
        f"用户请求：{request}"
    )

    artifacts = []
    for s in plan["plan"][:max_steps]:
        if s["agent"] not in agents:                 # 派给了不存在的 agent
            raise ValueError(f"未知 agent: {s['agent']}")
        out = agents[s["agent"]](task=s["task"], context=artifacts)
        artifacts.append({"step": s["step"], "agent": s["agent"], "output": out})

    # manager 自己验收/汇总（计划里的 "Review report"）
    return llm("审阅以下交付物并汇总成最终报告：\n" + format_artifacts(artifacts))
```

要点：

- **交接只传交付物**（artifacts），不是把 manager 的全部历史复制给每个子 agent——否则每个 agent 的上下文都会被撑爆（[04 篇](../02-数据与记忆/04-上下文工程.md)）；
- 计划里的 `agent` 字段要**校验**（对应 12 篇的 `validate_plan`：工具清单换成 agent 清单）；
- 想要"线性流水线"就直接 `run_linear`，**不要为了模式而模式**；
- 想要更深层级：把某个 agent 自己实现成 `run_team`（它也有自己的小团队）即可；all-to-all 要另外设计消息队列、轮数上限和终止条件，不建议一开始就上。

---

## 6. 踩坑与失败模式

| 症状 | 根因 | 对策 |
| --- | --- | --- |
| 第一步错了，后面全错 | 线性链 / 计划没有回退 | 每步产出做校验（code checks）；manager 把 review 当正式步骤；失败就重派/重规划 |
| 子 agent 的回答越来越长、越走越偏 | 交接时传了全部历史/上下文 | 只传本步任务 + 上一步交付物（必要时摘要，见 [04 篇](../02-数据与记忆/04-上下文工程.md)） |
| 派给了不存在的 agent / 职责重叠 | 计划是自由文本，没人校验 | agent 清单校验；每个 agent 一句话职责 + 明确输入输出 |
| 两个 agent 互相踢皮球 / 停不下来 | 没有轮数上限、没有终止条件 | 给消息数/轮数设上限（01 篇的终止条件）；指定唯一仲裁者 |
| all-to-all 模式下无法预测、无法排错 | 通信边太多、消息顺序不唯一 | 退回 hub 模式；或给通信加白名单 |
| 成本暴涨（延迟也涨） | 每个 agent 都是一次 LLM 调用 + 各自的 prompt/上下文 | 用 [16 篇](../04-工程化/16-成本与延迟优化.md) 的步骤级 benchmark；先问单 agent 能不能做 |
| 多个 agent 给出互相矛盾的结论 | 没有仲裁者 | 由 manager/writer 裁决，或投票；记录分歧来源 |
| 单个 agent 其实已经做得不错，拆了反而更差 | 为了模式而模式 | 用 eval 对比"单 agent"和"多 agent"两版（15 篇），没涨就回退 |

---

## 7. 自检题

1. 多智能体最大的好处是什么？代价是什么？
2. 线性流水线和 manager 编排的区别是什么？什么时候用线性就够了？
3. manager 模式和 12 篇的 Planning 有什么对应关系？`plan` 里的 `tool` 字段在 manager 模式里变成了什么？
4. 为什么说"manager 本身也是一个 agent"？它除了派活还做了什么？
5. 课程里四种通信模式各是什么？为什么 all-to-all 最难控制？
6. 交接到下一个 agent 时，应该传什么、不应该传什么？为什么？
7. 如果某一步的子 agent 失败了，你会怎么做？（联系 12 篇的重规划 / 09 篇）

## 我的理解 / 待确认

- 多智能体和 Planning 是**同一个东西的两个层次**：逻辑都是"先拆解、再按步骤执行"，区别只是执行者从"工具"升级成"带自己提示词和循环的 agent"。
- 「更难控制」在这里有了具体所指：**通信边越多（线性 → hub → 更深层级 → all-to-all），谁在什么时候说什么就越不确定**，终止条件和排错路径都要自己设计。
- 待确认：课程只讲到通信拓扑，all-to-all 模式下如何设定终止条件和轮数上限、以及多个 agent 结果冲突时的仲裁机制，需要后续查资料补充。

---

## 延伸阅读（可参考 wiki 文档）

- [Agent Graph（多循环编排）](../wiki-for-agent-learning/concepts/agent-graph.md)
- [Durable Harness（持久化执行 Harness）](../wiki-for-agent-learning/concepts/durable-harness.md)
- [Pi（Agent 系统）](../wiki-for-agent-learning/entities/pi.md)
