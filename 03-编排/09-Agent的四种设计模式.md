# 09 · Agent 的四种设计模式（Agentic Design Patterns）

## TL;DR

1. 想让 Agent 变强，只有四条路：**Reflection（反思）**、**Tool use（工具）**、**Planning（规划）**、**Multi-agent collaboration（多智能体）**。这四个是全集，不是菜单。
2. 它们**不是并列关系，而是性价比递减**：工具和反思便宜、收益确定；规划和多智能体威力大但**更难控制**。
3. 加能力的正确顺序：**先修工具 → 再上反思 → 再考虑规划 → 最后才是多智能体**。反着来，你会先把自己拖进一个调不动的系统。

---

## 1. 四种模式一览

| 模式 | 解决的问题 | 主要代价 | 可控性 | 建议位置 |
| --- | --- | --- | --- | --- |
| Tool use | 模型不知道 / 做不到 | 工具设计与维护 | 高 | 第一批就上 |
| Reflection | 一次做不对，但能看出错 | 多几轮 token | 高 | 第二批 |
| Planning | 路径长、容易跑偏 | 计划错了全错 | 中 | 任务确实长时 |
| Multi-agent | 单职责、并行、独立视角 | 通信损耗 + 调试爆炸 | 低 | 最后才考虑 |

> 这张表最重要的信息是最后一列。**前两个是"增强"，后两个是"重构"**——重构会改变系统的可预测性，而可预测性是你排查问题的唯一抓手。

四个模式各有一篇展开（本目录下）：

| 模式 | 展开篇 |
| --- | --- |
| Tool use | [10 · 工具使用与代码执行](10-工具使用与代码执行.md) |
| Reflection | [11 · 反思与自我修正](11-反思与自我修正.md) |
| Planning | [12 · 规划（Planning & Execution：JSON 计划 / 代码执行）](12-规划.md) |
| Multi-agent | [13 · Multi-agent 协作（线性流水线 / manager 编排 / 四种通信拓扑）](13-多Agent协作.md) |

---

## 2. Reflection：让 Agent 自己发现问题

### 原理

模型一次性生成的输出，是"第一次采样"的结果，没有任何压力去复查。但如果你把**具体的错误证据**放到它面前，第二轮往往能自己修好。差别不在"多想一遍"，而在**有没有客观反馈**。

所以反思的关键根本不是提示词写"请你仔细检查"，而是：**反馈必须是可验证的证据**。

### 三种强度，从弱到强

> 完整展开（含三条实现路径的代码、以及"如何证明反思真的有用"）见 [11 篇](11-反思与自我修正.md)。

| 级别 | 反馈来源 | 效果 | 适用 |
| --- | --- | --- | --- |
| L1 自评 | 让模型自己说"这里有什么问题" | 弱，容易自我肯定 | 只适合找措辞问题 |
| L2 可执行检查 | 跑代码 / 单测 / schema 校验 / 正则 | **最强**，错误客观 | 输出可被程序验证时 |
| L3 外部评审 agent | 另一个 agent 扮演 reviewer | 中等，成本最高 | 主观质量、设计类输出 |

L2 是性价比之王：**只要你的输出能被程序判对错，就绝对不要用模型去判**。

### 最小实现

```python
def reflect_loop(task: str, generate, check, max_rounds: int = 3):
    """generate(task, feedback) -> 输出；check(输出) -> (是否通过, 失败原因)"""
    feedback = ""
    best, best_score = None, -1
    for _ in range(max_rounds):
        out = generate(task, feedback)          # 带上一轮的失败原因重写
        ok, reason = check(out)
        if ok:
            return out
        # 保留"最好的一版"，而不是最后一版（见下方风险）
        score = _score(out, reason)
        if score > best_score:
            best, best_score = out, score
        feedback = reason
    return best
```

`check` 长什么样，决定了反思有没有用：

```python
import ast

def check_python(code: str) -> tuple[bool, str]:
    try:
        ast.parse(code)          # 1. 语法
    except SyntaxError as e:
        # 关键：给出"第几行、错在哪、期望什么"
        return False, f"第 {e.lineno} 行语法错误：{e.msg}。原文：{(e.text or '').strip()}"
    if "print(" not in code and "return" not in code:
        return False, "函数既没有 return 也没有 print，调用后拿不到结果。"
    return True, ""
```

真实的 `check` 更好用：
- **跑单测**：`pytest` 失败信息直接当 feedback，最强
- **schema 校验**：Pydantic / jsonschema 报错精确到字段路径
- **关键词/正则**：检查禁用词、必含字段（和 [15 篇的代码评估](../04-工程化/15-评测与错误分析.md) 同源）

### 风险

**反思会放大模型自己的偏好。** 它认为写得好的，可能正是你不想���的（比如反复加强营销腔）。而且多轮重写不保证单调变好——第三版可能比第一版差。所以上文的实现里保留了 `best` 而不是直接返回最后一轮。

---

## 3. Tool use：要"更准"，不是"更多"

> 语法、schema 细节、代码执行与沙盒、MCP/Skill/Plugin 的区别见 [10 篇](10-工具使用与代码执行.md)。本节只讲"怎么选对工具"。

### 先纠正一个常见理解

"加更多工具能提升效果"——只对前半段成立。工具数量增加会**降低选择准确率**：模型要在 30 个工具里挑，误选率远高于 5 个。所以准确的目标是：

> **更准的工具 = 描述能触发正确调用 + 返回值刚好够推理 + 粒度单一**

### 三个具体抓手

| 抓手 | 反例 | 正例 |
| --- | --- | --- |
| 描述写触发条件 | "查询用户信息" | "根据邮箱查用户档案。**用户提供了邮箱、且需要账号详情时使用**" |
| 返回值裁剪 | 工具返回整篇 HTML | 只返回 `{title, url, updated_at}` |
| 粒度单一 | `do_everything(action)` | `search_orders` / `refund_order` 分开 |

返回值裁剪特别容易被忽略：工具吐回 5000 token 的原始 JSON，模型要从里面自己找字段，既慢又容易看错。**能在工具里做完的过滤，就不要交给模型。**

### Planning 之前先问：这个工具该由模型选，还是由代码选？

确定性的调用（每次都一样）用代码直接调，不要过模型。只有"调不调、调哪个取决于输入"时才给模型。这就是 01 篇里"能不能画出流程图"在工具层面的体现。

---

## 4. Planning：先出步骤，再执行

> 课程的完整示例（客服 agent / 邮件助理）、JSON 化计划、以及"用代码执行来规划 + 沙盒"见 [12 篇](12-规划.md)。本节只讲怎么选、以及最大的坑。

### 原理

长任务跑偏的根本原因是**没有全局约束**：每一步都局部合理，连起来方向错了。规划把"拆解"和"执行"分开，拆解结果变成可审核、可干预的中间产物。

### 最小实现

```python
PLAN_PROMPT = """把任务拆成 3-7 个步骤，每步满足：
1) 只依赖前面步骤的结果；2) 能用一句话说清完成标准；3) 不需要额外信息就能做。
只输出 JSON：{"steps": [{"id": 1, "do": "...", "done_when": "..."}]}"""

def plan_then_execute(task, llm, step_fn, max_steps=7):
    steps = llm(PLAN_PROMPT + f"\n任务：{task}")["steps"]
    for s in steps[:max_steps]:
        result = step_fn(s["do"])           # 也可在此插入人工确认
        if not result:
            # 单步失败 → 重新规划，而不是硬着头皮往下走
            steps = llm(f"步骤「{s['do']}」失败了，重新规划剩余部分。").get("steps", [])
    return steps
```

### 收益与代价

- **收益**：计划可展示给用户确认（人机协作的关键卡点）；可复用（同类任务用同一份计划）；失败时能定位到具体步骤。
- **代价**：计划一旦错了，后面全错，且模型倾向于**忠实执行错误计划**而不质疑。所以必须配"每步失败就重新规划"。

### 最大的坑：过度规划

简单任务也拆 7 步，成本翻倍、还引入了本不存在的依赖关系。**加一道前置判断**：

```python
if is_simple(task):        # 步骤 < 3 或单轮能答
    return direct_answer(task)
```

---

## 5. Multi-agent：单职责的代价与收益

> 课程的完整示例（营销团队线性流水线、manager 编排）与四种通信拓扑（线性链 / 单层 hub / 更深层级 / all-to-all）见 [13 篇](13-多Agent协作.md)。本节只讲什么情况值得拆。

### 什么情况才值得

| 值得 | 不值得 |
| --- | --- |
| 子任务需要的上下文差异极大（写代码 vs 跑测试） | 只是想把一个大 prompt 拆开 |
| 子任务可并行 | 串行依赖强 |
| 需要**独立视角**避免自我确认（评审类） | 单个 agent 加个检查函数就能解决 |

吴恩达举的代码场景是最典型的例子：**写代码的 agent + 评审代码的 agent + 写单测的 agent**。三者互不共享上下文，评审者才能真的"挑刺"，否则它会跟着写作时的思路一起犯错。

### 最小结构

```python
def multi_agent(task):
    draft  = agent("你负责实现", task)
    review = agent("你负责挑错，不要重写代码，只列出问题和行号", draft)
    tests  = agent("你负责写会失败的测试，覆盖 review 指出的问题", f"{task}\n{draft}\n{review}")
    passed = run_tests(draft, tests)          # 回到代码世界验证，不靠 agent 说"通过了"
    return draft if passed else multi_agent(task + f"\n上次失败：{passed}")
```

注意最后的 `run_tests`：**多智能体之间互相说"没问题"是零信息量的**，必须有外部验证闭环，否则只是把模型的自信心复制了三份。

### 真实代价

- **上下文传递损耗**：agent 之间的交接只是文本，信息会丢，接手方要重新摸索
- **错误传播**：A 的错被 B 当事实继续用，越往后越难回溯
- **调试爆炸**：出错时要判断是哪个 agent、哪次交接出的问题
- **成本**：token 消耗通常是单 agent 的数倍

所以顺序上它排最后：**先把单 agent 的工具和反思做扎实，再考虑拆**。

---

## 6. 按症状选择模式

| 你观察到的症状 | 该加的模式 |
| --- | --- |
| 答案方向对，但细节错、格式错 | Reflection（L2 可执行检查） |
| 模型不知道、或编造事实 | Tool use |
| 任务一长就跑偏、忘记目标 | Planning |
| 上下文塞爆、子任务互相干扰 | Multi-agent |
| 需要有人挑刺，但自己不客观 | Multi-agent（评审 agent） |
| 单步就已经错了 | 都别加，先修 prompt 和工具描述 |

最后一行最容易被跳过：**反思、规划、多智能体都建立在"单步质量合格"之上**。单步不行时加模式只会放大错误。

---

## 7. 组合起来的骨架

四种模式不是替代关系，实际系统里往往叠两三层：

```mermaid
flowchart TD
    W["Workflow 外层（固定流程）"] --> P["Planning：先把任务拆成步骤"]
    P --> S["每个步骤"]
    S --> T["Tool use：调用检索 / 计算工具"]
    S --> R["Reflection：产出后跑检查"]
    R -- "不通过，带原因重写" --> S
    S -- "某步失败" --> P
    M["Multi-agent（仅在需要独立评审 / 上下文差异极大时插入）"] -.-> S
```

## 自检题

1. 为什么 L2（可执行检查）比 L1（模型自评）强？举一个你项目里能变成 L2 的场景。
2. "加更多工具提升效果"这句话哪里不对？工具从 5 个涨到 30 个，先恶化的是什么指标？
3. 规划的最大风险是什么？为什么读到"忠实执行错误计划"时要配重新规划？
4. 多 agent 之间互相确认"没问题"，为什么不算验证？必须补上什么？
5. 按第 6 节的表：如果你的 agent 单步就答错，正确的下一步动作是什么？

## 我的理解 / 待确认

- 关于"反思"：我原来理解成"让它多想一想"，现在理解成"给它客观错误证据"。这两种在效果上差很多。→ 展开见 [11 篇](11-反思与自我修正.md)
- 待确认：Planning 和 Multi-agent 都说"更难控制"，具体失控的表现是什么？→ Planning 见 [12 篇](12-规划.md)，Multi-agent 见 [13 篇](13-多Agent协作.md)（通信拓扑越复杂越难预测）；all-to-all 的终止条件、冲突仲裁机制仍待补。

---

## 延伸阅读（可参考 wiki 文档）

- [Agent Loop（证据驱动的循环）](../wiki-for-agent-learning/concepts/agent-loop.md)
- [Agent Graph（多循环编排）](../wiki-for-agent-learning/concepts/agent-graph.md)
- [Harness / Loop / Graph 与 Pi 模块的对应](../wiki-for-agent-learning/comparisons/harness-loop-graph-vs-pi.md)
