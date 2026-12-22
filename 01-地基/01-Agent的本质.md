# 01 · Agent 的本质：循环 + 工具 + 状态

## TL;DR

1. **Agent ≠ 更长的 prompt**。Agent 的核心是**模型在循环里自己决定下一步做什么**；Workflow 是**人提前把步骤写死**。
2. 最小可运行的 Agent 只有四个零件：**模型**、**工具清单**、**循环**、**终止条件**。没有第五个。
3. 大多数"Agent 不听话"，根因不是模型不行，而是三件事：**工具描述写得像天书**、**循环没有终止条件**、**上下文塞爆了**。

---

## 1. 先分清：Agent 还是 Workflow

这是最容易糊掉的概念。判断标准只有一条：**谁决定下一步？**

| 维度 | Workflow | Agent |
| --- | --- | --- |
| 控制流由谁定 | 代码（if/else、DAG） | 模型（运行时自己选） |
| 行为可预测性 | 高，能画出流程图 | 低，路径依赖输入 |
| 调试方式 | 断点 | 看 trace |
| 成本 | 固定、可估算 | 步数不定，可能爆预算 |
| 适合 | 步骤稳定的业务（审核、抽取、报表） | 步骤无法预先枚举（调研、排障、写代码） |

> 判断口诀：**如果你能画出完整流程图，就别用 Agent。** 用 Workflow 更稳、更便宜、更好测。

两者不是二选一。生产系统里常见的是 **Workflow 骨架 + 局部 Agent 节点**：外层流程写死，某个"信息不全需要自己找"的环节才交给 Agent。

### 1.1 任务适合度光谱（吴恩达课程）

现实里没有"这个任务该用 Agent 吗"的开关，只有一条 **从 Easier 到 Harder 的光谱**。三个维度上越靠右，Agent 的收益越大、风险也越大：

| 维度 | 偏左：更容易（适合 Workflow） | 偏右：更难（Agent 才有意义） |
| --- | --- | --- |
| 流程清晰度 | 清晰的分步流程 | 步骤事先未知 |
| 方法确定性 | 有标准操作规范可遵循 | 边走边规划、边解决 |
| 输入模态 | 只有文本 | 多模态（声音、图像） |

怎么用这张表：**逐个维度问自己"这个任务落在哪一侧"**，而不是给整个任务打一个总分。

- 三个都在左 → 直接写 Workflow，不要引入不确定性。
- 有一个明显在右 → Agent 收益开始出现，但要接受"路径不可预测"的代价。
- 三个都在右 → 这类任务目前仍难做好，先降级成"Workflow 包住 Agent 的一小步"。

> 一个常见直觉是"看后续流程是否稳定可控"——这个直觉是准的，对应到表里就是第一、二行：**步骤是否已知**。但需要用反例校准：一个"步骤清晰、但输入是多模态"的任务（比如按固定流程审核带图的工单），落在左二右一，仍然应该是 **Workflow + 一个多模态解析节点**，而不是 Agent。**输入模态不影响控制流归属**，它只影响单步能力。

---

## 2. 最小 Agent 循环（这才是本体）

一次完整循环分四拍，反复执行直到终止：

```mermaid
flowchart TD
    A["① 感知<br/>历史 + 工具定义 → 拼成上下文"] --> B["② 决策<br/>模型输出「调用某工具」或「回答」"]
    B --> C["③ 执行<br/>代码真正去跑这个工具"]
    C --> D["④ 观察<br/>把工具返回值写回历史"]
    D --> A
```

关键认知：

- **模型自己不执行任何东西**。它只会输出「我想调用 weather(city="上海")」这样一段结构化文本，真正的执行永远发生在你的代码里。所以"Agent 能删库跑路"的前提是**你给了它这个工具**。
- **状态存在历史里**。Agent 没有内建记忆，所谓"记忆"就是每次把之前的消息重新塞进上下文。上下文长度 = Agent 的能力上限。
- **每一轮都是无状态推理**。模型不记得上一轮"想过什么"，它只看到你传进去的 message 列表。想让它"记住"，就得写进去。

---

## 3. 从零写一个（不依赖任何框架）

先手写一遍，后面看框架源码才不会被迷惑。

```python
import json
from openai import OpenAI

client = OpenAI()
MODEL = "your-model-name"

# ① 工具 = 普通 Python 函数 + 给模型看的 schema
def get_weather(city: str) -> str:
    return f"{city}: 18°C, 多云"

TOOLS = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        # 描述要写「什么时候用」，不是「这个函数干什么」
        "description": "查询指定城市当前天气。用户问天气、气温、下雨时使用。",
        "parameters": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "城市中文名，如 上海"}
            },
            "required": ["city"],
        },
    },
}]

TOOL_IMPL = {"get_weather": get_weather}


def run_agent(question: str, max_steps: int = 8) -> str:
    messages = [
        {"role": "system", "content": "你是助手。需要外部信息时调用工具，信息足够就直接回答。"},
        {"role": "user", "content": question},
    ]

    for step in range(max_steps):
        # ①② 感知 + 决策：一次模型调用同时完成
        resp = client.chat.completions.create(
            model=MODEL, messages=messages, tools=TOOLS,
        )
        msg = resp.choices[0].message
        messages.append(msg.model_dump(exclude_none=True))

        # 终止条件 A：模型不再要工具，说明它准备回答
        if not msg.tool_calls:
            return msg.content

        # ③ 执行 + ④ 观察：模型可能一次要调多个工具
        for call in msg.tool_calls:
            fn = TOOL_IMPL.get(call.function.name)
            try:
                args = json.loads(call.function.arguments or "{}")
                result = fn(**args) if fn else f"错误：不存在工具 {call.function.name}"
            except Exception as e:
                result = f"工具执行失败：{e}"
            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": str(result),
            })

    # 终止条件 B：步数上限。必须有，否则可能无限循环烧钱
    return "抱歉，这个问题我没能在限定步骤内完成。"


print(run_agent("上海和北京今天哪个更适合出门？"))
```

对照这段代码看第 2 节那张图，四个零件的位置一目了然：

| 零件 | 代码里的位置 |
| --- | --- |
| 模型 | `client.chat.completions.create` |
| 工具 | `TOOLS`（给模型看）+ `TOOL_IMPL`（真正执行） |
| 循环 | `for step in range(...)` |
| 终止条件 | `if not msg.tool_calls` + `max_steps` |

---

## 4. 终止条件必须设计（这是新手第一大坑）

只靠"模型说不调工具了"就退出，是不可靠的。生产环境至少要四道闸：

| 闸门 | 作用 | 典型值 |
| --- | --- | --- |
| 无 tool_call | 正常完成 | — |
| 最大步数 | 防死循环 | 5–15 步 |
| 预算上限 | 防烧钱（token / 金额） | 按业务定 |
| 重复动作检测 | 防同一步反复失败 | 同工具同参数连续 2 次即中断 |

**重复动作**是最隐蔽的一类：模型拿同样的参数调同一个工具，工具报同样的错，它再调一次……表面在"思考"，实际在空转。所以观察回填时要把错误**写清楚且带提示**：

```python
except KeyError as e:
    result = f"失败：缺少参数 {e}。请检查必需参数后重试，或改用其他方式。"
```

错误信息里带上「下一步该干什么」，模型的自愈率会明显提升。

---

## 5. 常见失败模式对照表

| 症状 | 根因 | 对策 |
| --- | --- | --- |
| 该用工具时不用 | 工具 description 太抽象 | 写触发条件（"用户问 X 时用"），加 few-shot 示例 |
| 参数传错 | schema 缺少 description / 没有 enum 约束 | 字段写清格式和取值范围，必要时枚举 |
| 越调越偏 | 上下文里堆了大量无用工具输出 | 只回填必要字段，长结果做摘要 |
| 无限循环 | 没有步数上限 / 错误信息无指导性 | 四道闸 + 可操作的错误文案 |
| 一口气并发 10 个工具 | 提示词里没约束 | 明确"一次最多调用 1 个工具" |
| 前几步对、后面忘 | 上下文超限被截断 | 见 [06 记忆与状态](../02-数据与记忆/06-记忆与状态.md)、[04 上下文工程](../02-数据与记忆/04-上下文工程.md) |

---

## 6. 自检题

1. 为什么说「模型不执行工具，是代码执行的」？这句话对安全设计意味着什么？
2. 如果让你把上面第 3 节的代码改成"允许人工确认后才执行工具"，改动最小的位置在哪一处？
3. 一个流程固定为「读文件 → 抽取字段 → 写数据库」，你该用 Agent 还是 Workflow？为什么？
4. 模型连续两次用相同参数调用同一工具且都失败，你希望它接下来做什么？说明你的错误文案为什么能促成这个行为。

## 我的理解 / 待确认

（自己填：哪一条和你原来的理解不一样？哪一条你还没完全信服？）

---

## 延伸阅读（可参考 wiki 文档）

- [Agent Loop（证据驱动的循环）](../wiki-for-agent-learning/concepts/agent-loop.md)
- [Agent Harness（智能体工作空间）](../wiki-for-agent-learning/concepts/agent-harness.md)
- [Mori：Harness, Loop and Graph](../wiki-for-agent-learning/sources/mori-harness-loop-graph.md)
