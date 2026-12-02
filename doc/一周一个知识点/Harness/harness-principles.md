---
title: "Harness 原理：把模型变成能干活的系统"
summary: "拆解 AI Agent Harness 的定义、七层组件、六个核心机理与从零实现，含架构图与可运行代码"
tags:
  - agent
  - harness
  - context-engineering
  - ai-engineering
  - 一周一个知识点
read_when:
  - 想理解 Agent = Model + Harness 的确切含义
  - 要自己搭一个 Agent 运行时
  - 排查 Agent 跑偏、越用越笨、虚假完成等问题
created: 2026-12-02
---

# Harness 原理：把模型变成能干活的系统

> 同一颗大脑，为什么在不同产品里表现得像两种生物？为什么锁死模型权重、只改一层接口，就能让基准分数翻三倍？

2024 年 5 月，普林斯顿的一群研究者做了一件当时看起来像是「分类搞错了」的事：他们把 GPT-4 Turbo 的权重彻底锁死——不微调、不做提示词花样——只是把模型和代码库之间的那层接口重新设计了一遍，给它起了个名字叫 ACI（Agent-Computer Interface）。

结果是 SWE-bench 上的解决率从前沿方案的 **3.8% 跳到 12.47%**，三倍以上。模型的智力一点没变，变的是它「伸手」的方式：能一次看 100 行而不是整文件、改代码前先被 linter 拦一道、grep 的结果只列文件名而不糊一屏上下文。

这篇论文后来成了 **Harness Engineering** 这门学科的事实出生证明。它给出的结论比「多给几个工具」深得多：**模型能不能有效行动，取决于环境如何把状态、动作和反馈呈现给它。** 而这个「环境」，就是 harness。

---

## 目录

1. [从「一个纯函数」说起](#1-从一个纯函数说起)
2. [三层分工：Model / Scaffold / Harness](#2-三层分工model--scaffold--harness)
3. [主循环：harness 的心脏](#3-主循环harness-的心脏)
4. [七大组件全景](#4-七大组件全景)
5. [行动空间：把工具当成界面来设计](#5-行动空间把工具当成界面来设计)
6. [上下文治理：harness 的核心竞争力](#6-上下文治理harness-的核心竞争力)
7. [控制流与终止：谁来决定「做完了」](#7-控制流与终止谁来决定做完了)
8. [状态与恢复：让工作可以中断](#8-状态与恢复让工作可以中断)
9. [隔离与权限：沙箱不是一个布尔值](#9-隔离与权限沙箱不是一个布尔值)
10. [验证闭环：它怎么知道自己做对了](#10-验证闭环它怎么知道自己做对了)
11. [从零实现：一个 120 行的 harness](#11-从零实现一个-120-行的-harness)
12. [长任务的失忆问题](#12-长任务的失忆问题)
13. [同一套装置，三种用法](#13-同一套装置三种用法)
14. [失败模式图鉴](#14-失败模式图鉴)
15. [设计清单](#15-设计清单)

---

## 1. 从「一个纯函数」说起

剥到最里面，一个大语言模型非常简单：**它接收一串 token，输出一串 token，然后忘掉一切。**
一次 API 调用就是一个纯函数，`f(context) → next_tokens`。它没有状态的连续性，没有执行能力，不知道现在几点，也不会记住上一次调用说了什么。这些都不是模型的缺陷，而是它的架构定义。

于是一切你想要的能力，都必须由模型之外的代码补上：

| 你想让它做的事 | 模型原生为什么做不到 | Harness 补上的机制 |
| --- | --- | --- |
| 记住刚才聊了什么 | 每次调用都是无状态的 | 消息历史：把过去的事件重新拼进每一次 prompt |
| 真的改掉一个文件 | 它只能说「我想调用 write_file」 | 工具执行器：解析意图 → 校验 → 真正落盘 → 把结果写回 |
| 知道昨天的新闻 | 知识停在训练截止日 | 检索 / 搜索工具 + 即时注入 |
| 跑测试、装依赖 | 没有环境，也没有进程 | 沙箱、shell、包管理器、工作区 |
| 工作 6 小时不跑偏 | 单次调用没有时间概念，也没有目标持续性 | 循环控制、预算、检查点、进度文件、自我验证 |

把上面这一整列加起来，就是那条被反复引用的公式：

> **Agent = Model + Harness。**
> **如果你不是模型，那你就是 harness。**
> —— Vivek Trivedy（LangChain）

这个定义的价值不在于精确，而在于它**逼你换一种提问方式**。当有人说「我做了个 Agent」，更准确的描述是：「我做了一个 harness，然后把一个模型插了进去。」所以真实的问题不是「用哪个模型搭 Agent」，而是**「在第几步、什么时机，把什么上下文送进模型」**。

### harness 这个词本身

原义是**马具**——套在马身上、把马力传导到车上的那套皮带与挽具。马提供动力，马具决定这股动力往哪走、走多稳、能不能转弯。中文里也有译作「驾驭层」的，取「驾驭」二字，其实比音译更贴切。

同一个 Claude 模型，驱动一个聊天框、驱动 Claude Code、驱动一个企业 API 集成——权重完全相同，行为却像三种生物。差别全部来自马具。这也解释了一个常见困惑：**两个产品用同一个底层模型，体验可以天差地别**；反过来，同一个 harness 换一颗更强的模型，体验也会跳一级。模型、harness、产品，是三件不同的东西，混着聊就会对牛弹琴。

> [!warning] 三个最常见的误解
> **① 它不是 try-catch 包一层。**「防止模型挂掉」只是最低要求。好的驾驶舱不是让飞行员不坠机，而是让他能飞那些烂驾驶舱根本活不下来的任务。
>
> **② 它不是框架。** LangGraph、CrewAI 这类是*写* harness 的脚手架，不是 harness 本身。很多生产系统最后把框架拆了，因为控制流必须握在自己手里。
>
> **③ 它不是提示词工程。** 提示词是 harness 的一个输出物（一小段字符串），而 harness 是产生那段字符串、并围绕它组织整个生命周期的机器。

### 为什么是现在

作为有名字的学科，它只有一岁多；作为实践，大概三年。它突然变得重要，是因为三件事同时发生了：模型第一次**足够会调用工具**（可以循环 50 步而不崩）、任务从「回答问题」变成「完成工作」（几十分钟到几小时）、以及**上下文变成了真正的瓶颈**（能力越强，越想塞更多，塞得越多越糊涂）。

---

## 2. 三层分工：Model / Scaffold / Harness

社区里最常见的混乱，是把 scaffold 和 harness 混成一个词。区分它们有一个非常好用的法则：

> [!tip] 判断法则
> **模型能看见的，是脚手架（scaffold）。** 系统提示词、工具描述、输出格式约束、被拼进上下文的每一条消息——这些是「信息」，以 token 的形式进入模型。
>
> **模型看不见、但驱动它运行的，是运行时（harness）。** 循环、调度、分发、压缩、重试、终止、持久化——这些是「逻辑」，模型对它们的存在一无所知。

```mermaid
flowchart LR
    subgraph M["MODEL · 纯函数"]
        direction TB
        M1["f(tokens) → tokens"]
        M2["无状态 · 无循环 · 无法执行"]
        M1 --- M2
    end

    subgraph S["SCAFFOLD · 模型看得见的信息"]
        direction TB
        S1["system prompt"]
        S2["tool spec"]
        S3["output format"]
        S4["message history"]
    end

    subgraph R["RUNTIME · 模型看不见的逻辑"]
        direction TB
        R1["loop"]
        R2["dispatch"]
        R3["compact"]
        R4["retry / persist / stop"]
    end

    M -- "prompt ⇄ action" --> S
    S -.-> R
```

**图 1｜三层解耦。** 模型是纯函数；scaffold 是模型能看见的全部信息；runtime 是模型看不见、却决定它何时被调用、看到什么、何时停下的那套逻辑。日常讨论里说的「harness」，通常指这三者的容器，即 scaffold + runtime。

这个划分在实际工作里非常有用，因为它直接给出排查路径：**行为不对，先问「是信息错，还是逻辑错」**。

- 模型误解了任务 → 信息问题 → 改系统提示词、改示例、改工具描述。
- 模型看懂了但反复走错路 → 逻辑问题 → 改终止条件、加验证步骤、改上下文压缩策略。

把这两类混淆，就会出现那种典型浪费：明明循环在第 40 步已经迷路，团队却在不停改提示词措辞。

> [!note] 一个额外的层：outer harness
> Martin Fowler 的站点上有一个有用的补充区分：产品内置的（系统提示词、代码检索方式）是**内层 harness**；你在自己仓库、自己业务上叠加的那层配置与工作流（`AGENTS.md`、自定义 skills、hooks、验收脚本）是**外层 harness**。同一套 Claude Code，团队 A 和团队 B 用出完全不同的效果，差异主要在外层。

---

## 3. 主循环：harness 的心脏

所有 harness，从最简单的聊天框到最复杂的编码 Agent，内核都是同一个循环。你其实早就用过它——聊天界面本身就是最早的 harness：

```python
context = [{"role": "user", "content": goal}]

while True:
    # 1) 把当前事件流渲染成这一次调用要用的 messages
    messages = render(context, budget=120_000)

    # 2) 一次无状态推理，模型只看到 messages 这一个快照
    reply = llm(messages, tools=tool_specs())

    # 3) 记账：模型的输出本身就是一条事件，不管它是文本还是动作
    context.append({"role": "assistant", "content": reply.text,
                    "tool_calls": reply.tool_calls})

    if not reply.tool_calls:          # 没有动作了，交给终止判定
        if is_done(reply): break
        continue

    # 4) 由确定性代码执行，模型没有执行能力
    for call in reply.tool_calls:
        result = dispatch(call)       # 校验 → 授权 → 执行 → 驯服结果
        context.append({"role": "tool", "tool_call_id": call.id, "content": result})

    # 5) 此处是 harness 真正的工作区：压缩、纠偏、检查预算
    context = manage_context(context)

# 6) 停止之后的事：落盘、总结、清理沙箱、回报结果
finalize(context)
```

三个动作：**让模型决定下一步（输出结构化的动作）→ 由确定性代码执行 → 把结果追加回上下文 → 重复，直到它说完成。**

```mermaid
flowchart TD
    A["① 组装上下文<br/>system + 事件流视图"] --> B["② 模型推理<br/>一次无状态调用"]
    B --> C["③ 解析动作<br/>tool_calls / 纯文本"]
    C --> D["④ 校验 · 授权 · 执行<br/>驯服结果再入账"]
    D -->|"observation 写入事件流"| A
    C -.->|"无动作"| E{"终止判定"}
    D -.-> E
    E -->|"显式完成 / 预算耗尽 / 无进展 / 致命错误 / 人工中止"| F["停止 + 落盘"]
    E -->|"继续"| A
```

**图 2｜主循环。** 实线回路是主体；虚线分叉出去的终止判定，是绝大多数「Agent 跑飞了」事故真正出事的地方。注意：每条循环回到 ① 时组装的内容都不一样——这才是 harness 的真正工作。

### 一条容易被忽略的真相

循环看起来在「对话」，但物理上发生的事情是：**每一次调用模型，都是一次与过去毫无关系的全新推理**。模型没有记忆，只有你这次递给它的那串 token。「连续感」是完全由 harness 伪造出来的。

这意味着两件事。第一，**上下文不是缓存，是产品**：你决定放什么，就等于决定模型此刻是谁。第二，一个 30 步的任务 = 30 次独立推理 + 29 次把越来越长的历史重新送进去。第 30 次调用的成本里，前 29 步的废话全都在计费——而且在稀释注意力。

> 上下文不是存储空间，是注意力预算。每加一个 token，都在花掉模型看见其他 token 的能力。
> —— Anthropic, *Effective Context Engineering for AI Agents*

理解了这个，后面五个机理就都是它的推论了。

---

## 4. 七大组件全景

harness 的边界可以有很多种划法，比较干净的一种是按**解决什么问题**来分层：

| 层 | 职责 | 具体内容 | 决定什么 |
| --- | --- | --- | --- |
| **指令层**<br/>INSTRUCTION | 模型「是谁」 | 系统提示词、`AGENTS.md` / `CLAUDE.md`、Skills、输出契约、few-shot 示例 | 别写成 if-else 硬编码 |
| **能力层**<br/>CAPABILITY | 模型「能做什么」 | Tools、ACI 设计、MCP Server、子 Agent、bash / 代码执行 | 一切可靠性的上限 |
| **上下文层**<br/>CONTEXT | 模型「此刻看到什么」 | 组装、压缩、即时检索、渐进式披露、工具结果驯服 | 最容易出事、最少被认真设计 |
| **状态层**<br/>STATE | 模型「上一次做到哪」 | 会话记忆、长期记忆、事件日志、Checkpoint、进度文件 | 执行状态必须是业务状态 |
| **执行层**<br/>EXECUTION | 「动作发生在哪儿」 | 沙箱、文件系统 / git、进程与网络策略、权限闸门、超时并发 | 沙箱不是布尔值 |
| **质量层**<br/>QUALITY | 「它怎么知道做对了」 | 验证循环、自我纠错、护栏、人工审批、错误压缩、评测关卡 | 看起来可靠 vs 真可靠 |
| **运维层**<br/>OPS | 「出问题能否复盘」 | 链路追踪、成本预算、漂移检测、生命周期、回放重试 | 能不能查、能不能重放 |

**图 3｜harness 的七层。** 越往下越接近基础设施，越往上越接近产品语气。实际系统通常只重点建设其中 2–3 层——编码 Agent 的重心在上下文层与执行层，客服 Agent 的重心在指令层与质量层。

这张图最重要的作用是**定位**。当有人说「我们的 Agent 不太行」，你可以顺着七层问：是能力不够（工具太少/太糙），还是上下文太脏，还是状态丢了，还是根本没办法验证？大多数团队的问题落在第 3 层和第 6 层，而他们花时间的地方在第 1 层。

> [!tip] 一个反直觉的优先级
> 如果只能改一层，**优先改能力层（工具设计）**，因为它同时决定上下文质量。工具设计得好，脏数据根本进不来；工具设计得差，后面所有压缩、摘要、检索都只是在给垃圾做减量。这也是第 5 节要展开讲的。

---

## 5. 行动空间：把工具当成界面来设计

这是 harness 里**投入产出比最高**的一块，也是最容易被糊弄过去的。绝大多数团队的做法是：把内部 REST API 包一层，生成 JSON Schema，塞给模型，收工。

但工具不是 API 的薄封装。API 是给**人**设计的：人有文档、有 IDE 补全、记得住参数顺序、看一眼错误码就知道去哪查。模型没有这些。它只有一段描述文字，和一次机会。

> 就像提示词工程需要好的措辞，好的 ACI 设计能显著提升 Agent 表现。我们论文里的基线 Agent 没有调优过的 ACI，成绩远差于 SWE-agent。
> —— SWE-agent 论文（arXiv 2405.15793, NeurIPS 2024）

这个结论的力度在于实验设置：**同一个模型、同一份权重、同一个基准**，只改接口。SWE-bench 解决率 3.8% → 12.47%。他们改的四件事，现在看每一条都直指「模型的工作记忆很贵」：

| ACI 设计 | 没有它会怎样 | 为什么有效 |
| --- | --- | --- |
| 专用文件查看器，一次只看 100 行 | `cat` 一个 3000 行文件，一次烧掉几万 token，其中 95% 与当前问题无关 | 把「读文件」从一次性倾倒，变成可控的、可重复的取样动作 |
| 有状态游标，记住上次看到哪 | 模型要靠自己复述行号来定位，几次之后就错乱 | 状态放在 harness 里，而不是要求模型用 token 记住它 |
| 编辑前跑 linter，语法错直接拒绝 | 一个缩进错误滚进下一轮，模型基于坏文件继续推理，越走越偏 | 把校验从「模型的责任」变成「环境的义务」——错误在入口就被挡住 |
| 搜索只列文件名 | 每个命中都带三行上下文，50 条命中糊满一屏，模型反而更难判断 | 给的是索引，不是内容；需要时再按路径取——渐进式披露 |
| 空输出显式声明 | 模型看到空字符串，误以为自己调用失败，开始重试或换工具 | `"命令成功执行，没有输出"`——一句十来个 token 的话，消掉一整类误判 |

### 同一个能力，两种接口

下面两段实现的是同一件事——在仓库里搜索一个符号。左边是典型 API 式封装，右边是面向模型的 ACI 设计。差别不在功能，在**返回给模型的东西**。

```python
# ─────────── A 版：API 式封装（看起来对，实际有毒） ───────────
def search_symbol(name: str) -> str:
    """在仓库中搜索符号定义"""
    result = subprocess.run(["grep", "-rn", name, "."], capture_output=True, text=True)
    return result.stdout          # 可能是 800 行、也可能是 0 字节


# ─────────── B 版：面向模型的 ACI 设计 ───────────
def search_symbol(name: str, offset: int = 0, limit: int = 20) -> dict:
    """
    在仓库中按符号名搜索。返回文件名与命中次数，不含代码内容。
    如需查看具体位置，请随后用 read_file 打开对应路径。
    """
    hits = grep_count(name)                       # 先聚合，不直接吐原始输出
    page = hits[offset : offset + limit]

    # 空结果必须显式声明，否则模型会误判为失败并重试
    if not hits:
        return {"ok": True, "total": 0,
                "note": "搜索成功执行，但没有找到匹配项。可尝试更短的关键词。"}

    return {
        "ok": True,
        "total": len(hits),                       # 让模型知道全貌有多大
        "showing": f"{offset}-{offset + len(page)}",
        "matches": [{"path": h.path, "count": h.count} for h in page],
        # 可寻址的下一步：告诉它怎么继续要
        "next": (f'search_symbol("{name}", offset={offset + limit})'
                 if offset + limit < len(hits) else None),
        "hint": "要查看内容请用 read_file(path, start_line, limit)。",
    }
```

右边那版多出来的三件事，值得单独记一下：**上限、摘要、可寻址的下一步**。返回里带 `truncated: true` 和 `next: grep(..., offset=50)`，等于告诉模型「还有更多，你可以继续要」——它就不会因为看不到全貌而胡乱推测。

> [!important] 工具设计的四条硬规则
> **① 单一职责。** 如果一个工具的描述需要三句话解释「什么时候用它」，说明它该拆。`read_file` 就只读文件，不要顺便支持写。
>
> **② 输出有上限。** 任何可能返回不可控长度的工具，都必须自带截断 + 落盘 + 指针。默认值写死在工具里，不要指望模型自己设 `limit`。
>
> **③ 错误信息要能自我纠正。**「参数非法」是废信息；「`path` 必须以 / 开头，你传的是 `src/main.py`，应为 `/src/main.py`」——模型下一轮就能改对。
>
> **④ 提供少量通用工具。** 一个 `bash` 往往胜过二十个细碎工具，因为模型在训练时见过海量的 shell 使用。代价是必须配合沙箱。

### 工具数量的反直觉曲线

工具不是越多越好。每个工具的定义（名字 + 描述 + schema）都要常驻上下文，二十个工具轻松吃掉 4–6k token，**而且是每一步都在吃的固定税**。更麻烦的是选择困难：如果一个人看这堆工具都挑不出来，模型更挑不出来。

这也解释了为什么现在流行**工具延迟加载**：启动时只给模型一份「工具目录」（一行一个名字 + 一句话），真要用时再加载完整定义。这跟渐进式披露是同一个思路，只不过作用在工具空间上。

---

## 6. 上下文治理：harness 的核心竞争力

如果你只记住这篇文档里的一个机理，就记这个。

Transformer 的注意力是 n² 的：每个 token 要跟其他所有 token 建立关系。序列越长，每一对关系分到的注意力就越稀薄。同时模型在训练时极少见到超长序列，所以它对远处的召回能力天然更弱。结果不是「到了某个长度突然崩掉」，而是**一条缓慢下滑的曲线**——Anthropic 把它叫 **context rot（上下文腐坏）**。

工程侧的观察更刺人：分析了十万量级的开发者会话之后，有人把大窗口**中间那 40%–60% 的区间**称为「dumb zone」——模型在这个填充度下，回忆和推理都明显变差。这跟经典的「lost in the middle」现象是同一个东西：信息在开头和结尾被利用得最好，埋在中间就容易被忽略。

> [!warning] 由此得到一条反常识的结论
> 上下文工程的正确方向是**做减法**，不是做加法。1M 窗口改变的是「能塞多少」，不是「模型能用好多少」。它给你的是更晚才开始治理的缓冲，不是免于治理的自由。

### 一句原则，和一条四级管线

指导原则一句话：**找到能最大化期望结果的最小高信号 token 集合。** 落到实现上，就是一条按成本排序的压缩管线——**便宜的先用，昂贵的压轴**。字符串替换是微秒级，调模型做摘要要几秒还花钱，所以顺序绝不能反。

```mermaid
flowchart TD
    P["每次调用模型前<br/>manage_context()"] --> L1

    L1["L1 · budget<br/>单个工具结果超阈值 → 全文落盘，只留路径 + 200 字预览<br/>无损 · 微秒级"]
    L2["L2 · micro<br/>较早轮次的工具结果正文替换为 stub，保留最近 N 条<br/>近无损 · 毫秒级"]
    L3["L3 · auto summary<br/>仍超阈值 → 整段历史摘要成一条消息，新窗口继续<br/>有损 · 秒级 + 计费"]
    L4["L4 · reactive<br/>上游已拒绝请求 → 硬截断头部并重摘要，带重试上限<br/>兜底 · 最后手段"]

    L1 -->|"仍超预算"| L2
    L2 -->|"仍超预算"| L3
    L3 -->|"仍超预算"| L4
    L1 -.->|"达标"| OK["返回这一轮上下文"]
    L2 -.->|"达标"| OK
    L3 -.->|"达标"| OK
```

**图 4｜四级压缩管线。** 关键在顺序：先做可逆的搬移（L1、L2），只有在预算仍然超标时才动有损摘要（L3）。反过来做，等于用最贵、最伤信息的手段去解决最便宜就能解决的问题。

```python
MAX_RESULT_CHARS = 8_000      # 单条工具结果超过它，就落盘
PREVIEW_CHARS    = 200        # 上下文里只留这么多
KEEP_RECENT      = 4          # 最近 4 条工具结果不动
TOKEN_LIMIT      = 120_000    # 触发摘要的预算线

def manage_context(messages: list[dict], summarizer=None) -> list[dict]:
    """每次调用模型之前都跑一遍。顺序即成本顺序，不可颠倒。"""
    _budget(messages)                                       # L1 无损
    _micro(messages, KEEP_RECENT)                           # L2 近无损
    if summarizer and estimate_tokens(messages) > TOKEN_LIMIT:
        messages = _auto(messages, KEEP_RECENT, summarizer)  # L3 有损，压轴
    return messages


def _budget(messages):
    """巨型工具结果：先落盘，再缩小。顺序反了，切掉的内容就找不回来。"""
    for m in messages:
        if m.get("role") != "tool" or len(m["content"]) <= MAX_RESULT_CHARS:
            continue

        path = artifacts_dir / f'{m["tool_call_id"]}.txt'
        path.write_text(m["content"])          # ← 先存档（失败则直接抛，不改 message）
        m["content"] = (
            f"[完整结果已写入 {path}，共 {len(m['content'])} 字符]\n"
            f"预览：{m['content'][:PREVIEW_CHARS]}...\n"
            f"如需全文请用 read_file('{path}')。"
        )


def _micro(messages, keep_recent):
    """旧的工具结果正文换成 stub。信息没销毁，只是移出视线。"""
    tool_idx = [i for i, m in enumerate(messages) if m.get("role") == "tool"]
    for i in tool_idx[:-keep_recent] if keep_recent else tool_idx:
        messages[i]["content"] = "[旧工具结果已清理；如需此内容请重新调用对应工具]"
```

两个实现细节值得单独强调，因为错一次就永久丢数据：

- **先存档，再缩小。** L1 的顺序必须是「写盘成功 → 替换成预览」。反过来的话，被切掉的那段内容就再也找不回来了。
- **摘要要保召回率，不是保精确率。** 压缩时宁可多留看似无关的细节（尤其是失败的尝试、被否掉的方案），因为「我们试过 X 不行」这类信息一旦丢失，模型会再试一次 X。这是长任务里最常见的重复劳动来源。

### 比压缩更好的办法：一开始就别让它进来

压缩是补救。更彻底的治理发生在入口，而入口治理最有效的手段是**子 Agent 上下文防火墙**。

机制很简单：主 Agent 把「去把 X 查清楚」当成一个任务整体派出去。**子 Agent 在自己独立的上下文窗口里完成全部探索**，结束时只交回一段结构化摘要，然后整个子窗口被丢弃。

```mermaid
flowchart LR
    subgraph A["没有子 Agent"]
        direction TB
        A1["主 Agent 自己 grep → 800 行"] --> A2["read × 20 文件"]
        A2 --> A3["grep 确认调用方"]
        A3 --> A4["复制源码放大"]
        A4 --> A5["全部落入主窗口<br/>+37k tokens，99% 无关"]
    end

    subgraph B["有子 Agent"]
        direction TB
        B1["派发一个问题<br/>~几十 token"] --> B2["子窗口：自由探索 · 大量试错<br/>grep / read / 验证，数万 token"]
        B2 --> B3["蒸馏 → 结构化摘要"]
        B3 --> B4["只有摘要回到主窗口<br/>+300 tokens"]
        B2 -.->|"子 Agent 结束即丢弃"| X["（进程级隔离）"]
    end
```

**图 5｜子 Agent 作为上下文防火墙。** 进出不对称，才是防火墙的本质：出去几十 token 的问题，回来几百 token 的摘要，中间高达数万 token 的探索发生在子 Agent 自己的窗口里。代价是延迟（启动 + 摘要返回通常几秒）和「子 Agent 只看自己那片」的视野局限，所以它适合**可并行的探索型任务**，不适合强串行依赖的重构。

### 三种抗遗忘技术的适用面

Anthropic 把长任务的上下文技巧归为三件，它们的适用场景并不重叠，选错会事倍功半：

| 技术 | 本质 | 适合 | 不适合 |
| --- | --- | --- | --- |
| **压缩** `compaction` | 把历史摘要成一条消息，在新窗口继续 | 长时间来回对话，讨论本身就是过程 | 需要精确回溯某个早期细节的任务——摘要一定会丢 |
| **结构化笔记** `NOTES.md` | Agent 主动把进度写到窗口之外，需要时读回 | 有清晰里程碑的迭代型工作（改代码、跑实验） | 一次性、无阶段的任务，写笔记纯属开销 |
| **子 Agent** | 隔离执行，只回传蒸馏结论 | 可并行、探索量大、结论可压缩的研究型任务 | 强依赖、需要同时看到全局的任务 |

现实系统通常是混合的：**重要的预加载，其余即时探索**。Claude Code 就是一个例子——启动时读 `CLAUDE.md`（预加载，换速度），但看大文件时用 `head` / `tail` 做定向取样而不是整份塞进来（即时检索，省注意力）。

---

## 7. 控制流与终止：谁来决定「做完了」

一个看起来能跑、但在生产里会出事的循环，通常长这样：

```python
# 反模式：把所有决定权交给模型
while True:
    reply = llm(messages, tools=tools)
    messages.append(reply)

    if reply.tool_calls:
        for c in reply.tool_calls:
            messages.append(run(c))    # 不校验、不落盘、不记账
    elif "完成" in reply.text:          # 靠字符串判断！
        break                          # 没有预算、没有超时、没有无进展检测
```

问题不在 `while True`，在于**把终止权完全交给了模型**。模型的「我完成了」是一个*声明*，不是一个*事实*。它可能在任务只完成 60% 时这么说（因为上下文里已经没有未完成的部分了——被压缩掉了），也可能在死循环里永远不说。

> [!important] 核心原则：终止条件是 harness 的属性，不是模型的责任
> 模型只负责「下一步做什么」。**「什么时候不许再做了」必须由确定性代码判定。** 这是 12-Factor Agents 里 Factor 8（own your control flow）和 Factor 10（small, focused agents）的共同内核：控制流是你的，不是框架的，更不是模型的。

一个负责任的终止控制器至少要管五类信号，它们不是替代关系，是并列关系——任何一个触发就停：

```python
@dataclass
class Budget:
    max_steps: int = 60
    max_tokens: int = 2_000_000
    deadline_s: float = 1800
    used_steps: int = 0
    used_tokens: int = 0

def check_stop(state, budget, step) -> str | None:
    # ① 显式完成 —— 但只是「它说完成了」，仍需外部验证
    if state.declared_done:
        return "declared_done"

    # ② 预算耗尽 —— 三类都要有，只算步数会漏掉长输出把 token 烧穿的情况
    budget.used_steps += 1
    budget.used_tokens += step.prompt_tokens + step.completion_tokens
    if budget.used_steps > budget.max_steps:      return "budget_steps"
    if budget.used_tokens > budget.max_tokens:    return "budget_tokens"
    if time.time() - budget.started > budget.deadline_s: return "deadline"

    # ③ 无进展 —— 最容易漏、也最贵的一类
    fp = fingerprint(step)                        # 工具名 + 归一化参数 + observation 摘要
    if recent_count(state.fingerprints, fp, last=6) >= 3:
        return "no_progress"

    # ④ 致命错误 —— 区分「可重试」与「重试也没用」
    if state.last_error and state.last_error.fatal:
        return "fatal_error"

    # ⑤ 人工中止
    if state.cancel_requested:
        return "cancelled"

    return None
```

### 「无进展」比「超预算」更值得监控

预算耗尽是显性的，你一定会发现。真正让 Agent 隐性地烧掉两小时的是**无进展循环**：模型反复做同一件事，每次结果略有不同，它以为自己在推进。

检测办法不复杂：把每次动作归一化成一个指纹（工具名 + 关键参数），如果最近 N 步里同一个指纹出现超过 K 次，就判定打转。更严一点，把**反馈内容**也纳入指纹——如果连续三步的 observation 语义上等价（比如每次都是同一个测试的同一个报错），那基本可以确定它在原地磨。

判定为无进展之后不要直接失败退出，那太浪费。更好的处理是**升级**：给模型一条强制的纠偏消息（「你已经连续 4 次尝试修改同一个文件且测试仍然失败，请停止试错，先说明你的假设，或换一种策略」），或者转人工。

### micro-agent：把「让模型自己找路」的野心收回来

一个经过验证的架构取向是：**主流程仍然是确定性的有向图，只在特定节点插入小型的 Agent 循环，每个循环只处理 3–10 步。**

HumanLayer 的部署机器人就是这种结构：CI/CD 大部分是确定性代码，PR 合并、测试通过之后，交给一个 Agent 处理部署。Agent 提议「先部署前端」，人可以说「不，先后端」，它调整计划。部署一完成，控制权立刻回到确定性代码去跑端到端测试。

好处是三重的：上下文可控（每个小循环只装必要信息）、职责清楚（一个 Agent 只干一件擅长的事）、失败可定位（出错时你知道是哪个节点）。代价是你要写更多编排代码——但那是你已经会的软件工程。

---

## 8. 状态与恢复：让工作可以中断

一个常见的坏设计是：Agent 的对话历史存在一个地方（内存里的 messages 数组），业务的进度存在另一个地方（数据库里的 status 字段）。两者需要同步，而同步一定会失败——尤其是当进程被杀、超时、或人在中途点了暂停。

12-Factor Agents 的 Factor 5 说的是：**统一执行状态与业务状态**。落到实现上，一个干净的解法是把一切表达成**事件日志**：模型输出是事件，工具调用是事件，工具结果是事件，人的审批也是事件。业务进度不是另一个字段，而是从事件流里推导出来的视图。

```python
# 一切皆事件。状态不是另一个字段，而是事件流的推导视图。
@dataclass
class Event:
    seq: int
    type: Literal["llm_output", "tool_call", "tool_result",
                  "approval", "error", "checkpoint", "done"]
    data: dict

class Run:
    def __init__(self, store): self.store, self.log = store, []

    def append(self, ev: Event) -> None:
        self.log.append(ev)
        self.store.append_event(self.run_id, ev)      # 先落盘，再推进内存状态

    def resume(self) -> "Run":
        self.log = self.store.load_events(self.run_id)  # 重放
        return self

    def view_messages(self, budget) -> list[dict]:
        # 同一份日志，渲染成这一轮要用的上下文视图
        return render(self.log, budget=budget)


# 有副作用的工具：幂等键由 harness 生成，模型永远不知道它的存在
def dispatch(call, run: Run):
    key = f"{run.run_id}:{call.step_index}:{call.name}"     # 确定性、可复算

    if (cached := run.store.lookup_effect(key)) is not None:
        return cached                                        # 已执行过，直接返回旧结果

    authorize(call)                                          # 权限在执行层
    result = TOOLS[call.name](**call.args)
    run.store.record_effect(key, result)                     # 记账，与执行同一事务
    return result
```

这个设计的三个副产品，是它真正的价值：

- **可暂停 / 可恢复。** 进程随时可以死。重启后从最后一个事件重放，状态天然一致。工具调用如果带副作用，需要配合幂等键。
- **可回放。** 出了事故，把事件流喂回同一个 harness，能复现当时的每一步。这是唯一能真正定位「它为什么走了那条路」的手段。
- **可审计。** 谁在什么时候批准了什么，本身就是事件。合规要求通常就满足了。

> [!warning] 最容易被忽略的一件事：副作用账本
> 「重试」在纯函数里是安全的，在真实世界里不是。如果 Agent 在调用「提交订单」之后进程崩了，恢复后它很可能再提交一次。
>
> 解法是给**所有有副作用的工具**加幂等键（通常由 harness 生成，如 `run_id + step_index + tool_name`），并在执行前查账本：这个键已经执行过就直接返回上次的结果，不重复执行。这个机制属于 harness，绝不能指望模型自己想明白「我刚才是不是已经提交过了」。

### 长任务的失忆问题，和它的标准解法

当任务跨越多个会话（几小时、跨天），模型每次启动都是一张白纸。Anthropic 在一篇关于长周期 Agent 的工程文章里给了一个很具体的模式：**初始化 Agent + 增量 Agent**。

第一次会话由一个初始 Agent 搭建环境、写好脚手架；之后的每次会话，由编码 Agent 在前面的基础上做**增量推进**。因为新会话没有上一次的记忆，交接必须靠文件完成：

| 交接物 | 作用 |
| --- | --- |
| `claude-progress.txt` | 纯文本进度日志：做完了什么、卡在哪、下一步打算做什么。启动时第一件事就是读它 |
| `feature_list.json` | 功能清单，每项带一个 `passes` 字段。Agent 不许靠记忆判断完成度，只能靠这个字段 |
| git 历史 | 让 Agent 能看懂「上一次改了什么」，也能 `revert` 掉一个坏改动——撤销能力是自主性的前提 |

这套东西看起来土，但它解决了一个非常本质的问题：**状态不能只活在上下文窗口里**。窗口是会清空的，文件不会。所以 harness 的一个核心职责，就是持续把「需要跨会话幸存的东西」从窗口搬到磁盘上。

---

## 9. 隔离与权限：沙箱不是一个布尔值

当 Agent 能执行代码之后，最大的风险不是它乱来，是你不知道它能走多远。

| 维度 | 隔离强度 | 说明 | 适用 |
| --- | --- | --- | --- |
| ① 进程内 / Local Workspace | ★☆☆☆☆ | 同进程同用户执行，几乎没有隔离 | 本地 CLI 工具 |
| ② 容器 / Container | ★★★☆☆ | 独立文件系统 + 独立依赖，镜像可复现。注意默认网络出口往往是开的 | 编码 Agent 的标准配置 |
| ③ MicroVM | ★★★★★ | 硬件级隔离，一次一实例，任务结束即销毁，不可复用 = 不可累积污染 | 多租户平台、执行不可信代码 |
| ④ 凭证代理 / Credential Broker | 正交 · 必选 | 沙箱里永远没有真实密钥，只能请求「用这个身份调这个接口」，由代理注入并审计 | 所有场景 |

**图 6｜隔离的四个维度。** 它们不属于同一条轴：文件隔离不自动约束网络，进程限制不自动防止凭据泄漏，临时环境也不等于输入依赖可信。所以 harness 必须**表达实际能力**，而不是只记一个 `sandbox=true`。

工作区契约必须显式声明：`workspace_id`、`base_commit`、`writable_paths`、`net_egress`、`cpu/mem`、`installed_runtime`、`secret_handles`、`artifact_export`、`retention`。

这里有一个容易被忽略的推论：**模型的行动空间越大，harness 的表达责任越重。**

当 Agent 只有三个查询 API，沙箱是什么无所谓。当它能读写文件、跑 shell、开浏览器，最重要的接口就不再是某个函数名，而是**整个工作环境**——行动发生在哪个可寻址的环境里、以什么权限、改动的基线是什么。这个问题比「用什么容器」重要得多。

### 权限闸门分级

把权限设计成一个从「全自动」到「每次都要问」的梯度，而不是二选一：

| 级别 | 典型动作 | 机制 |
| --- | --- | --- |
| 自动 | 读文件、grep、跑只读命令 | 直接执行，仅记录事件 |
| 记录后自动 | 写工作区内文件、跑测试、装依赖 | 执行但留痕，事后可回滚（依赖 git / 快照） |
| 预授权 | 删除文件、强推、改配置 | 需要显式规则命中（路径白名单 + 操作白名单），否则降级 |
| 人工确认 | 发邮件、下单、调外部付费 API、跨出工作区 | 中断为「待审批」事件，等人点头；超时自动放弃 |
| 禁止 | 读密钥、改系统目录、访问生产库 | 工具层面直接不暴露，不是靠提示词请求它别做 |

> [!danger] 最危险的一类设计：用提示词当护栏
> 系统提示词里写「不要删除除 X 以外的文件」，不是权限控制，那是**建议**。模型在长任务里、在上下文被压缩之后、在被错误信息误导之后，会违反建议。
>
> 真正的护栏只有两种形态：**工具不暴露**（它没有这个能力），或**执行层拒绝**（有这个能力但调用被拦）。提示词可以降低发生概率，不能承担安全责任。

---

## 10. 验证闭环：它怎么知道自己做对了

这是把玩具和工具区分开的一层，也是最需要投入设计、最难外包给模型的一层。

模型判断「完成了」的依据是上下文。而上下文是它自己写的、被压缩过的、充满它自己预期的。这意味着**它对自己的成果有一种系统性的乐观**：写了代码 → 看起来对 → 宣布完成。测试没跑，或者跑了但没看输出。

解法的核心思想是：**把「完成」的定义从模型的语言里挪到机器的判定里。** 三层递进：

**第一层：可执行的验收标准。** 不要写「确保功能正常」，要写「`pytest tests/test_auth.py -q` 返回 0」。差别不是措辞，是**能否被 harness 独立验证**。一旦验收标准是一条命令，harness 就能在模型宣布完成后自己跑一遍，跑不过就打回去。

**第二层：让校验发生在动作入口。** SWE-agent 的 linter 就是这个思路的典范：编辑命令发出后不立即落盘，先做语法检查，不合格**直接拒绝这次编辑并把错误返回给模型**。模型下一轮看到明确的语法错误，会自己修。这比「写完之后再检查」好得多，因为坏状态从未进入文件系统，也就从未进入后续的推理基础。

**第三层：独立验证者。** 当任务复杂到无法用一条命令判定，可以让另一个 Agent 来验收。关键设计是**验证者不能是执行者的延续**——它必须是一个干净的上下文，只拿到「需求 + 产出」，不拿到「执行者的自我辩护」。

```python
def finish(run, result, spec) -> bool:
    """模型说完成了。现在由 harness 独立判定。"""

    # ① 可执行的验收标准：任何一个失败就打回
    for cmd in spec.acceptance_commands:                     # 如 pytest -q
        r = sandbox.run(cmd, timeout=300)
        if r.exit_code != 0:
            run.append(Event(run.next_seq(), "error", {
                "kind": "acceptance_failed",
                "cmd": cmd,
                # 错误压缩：只留结论与关键行，不塞整个 traceback
                "detail": summarize_failure(r, max_lines=15),
            }))
            return False

    # ② 独立验证者：干净上下文，只给需求 + 产出，不给执行者的自我辩护
    verifier_messages = [
        {"role": "system", "content": "你是审查者。只依据需求与产出判断，不推测动机。"},
        {"role": "user",   "content": f"需求：\n{spec.requirement}\n\n产出：\n{result.diff}"},
    ]
    verdict = llm(verifier_messages, schema=Verdict)         # {pass: bool, reasons: [str]}
    return verdict.pass_
```

注意 `verifier_messages` 里**没有塞执行过程的记录**。这是刻意的：一旦验证者读到「我这样改是因为……」，它就会开始为那个理由找合理性，而不是独立判断结果对不对。上下文隔离在这里不只是省 token，是**保证判断独立性的必要条件**。

> [!important] 一条值得写进团队规范的规则
> **凡是「完成」由模型自己声明的流程，都必须有一个 harness 侧的、独立于模型叙事的验证点。** 没有这个验证点的自动化，本质上只是把人工检查延后到了事故之后。

---

## 11. 从零实现：一个 120 行的 harness

下面这个实现刻意做成「够小、够完整」：它包含主循环、工具分发、上下文压缩、终止控制、事件持久化五个部分，加起来约 120 行。省略的是模型客户端和具体工具的实现——那些是业务，不是 harness。

```python
import json, time
from pathlib import Path
from dataclasses import dataclass, field

@dataclass
class Budget:
    max_steps: int = 40
    max_tokens: int = 1_000_000
    deadline_s: float = 900
    steps: int = 0
    tokens: int = 0
    started: float = field(default_factory=time.time)

class Harness:
    def __init__(self, llm, tools: dict, budget: Budget, workdir: Path):
        self.llm, self.tools, self.budget = llm, tools, budget
        self.workdir = workdir
        self.artifacts = workdir / ".artifacts"; self.artifacts.mkdir(exist_ok=True)
        self.log: list[dict] = []          # 事实：发生了什么的完整记录
        self.fingerprints: list[str] = []

    # ── 上下文层：把日志渲染成这一轮要用的视图 ──────────────────
    def render(self) -> list[dict]:
        msgs = [{"role": "system", "content": SYSTEM_PROMPT}]
        for ev in self.log:
            if ev["kind"] == "result" and len(ev["content"]) > 8000:
                p = self.artifacts / f'{ev["id"]}.txt'
                p.write_text(ev["content"])                    # 先存档
                ev["content"] = f"[全文见 {p}] 预览：{ev['content'][:200]}"   # 再缩小
            msgs.append(ev["message"])
        return msgs

    # ── 终止层：五类信号并列，任一触发即停 ────────────────────
    def should_stop(self, reply) -> str | None:
        self.budget.steps += 1
        if reply.declared_done:                    return "done"
        if self.budget.steps > self.budget.max_steps:   return "budget"
        if self.budget.tokens > self.budget.max_tokens: return "budget"
        if time.time() - self.budget.started > self.budget.deadline_s: return "deadline"
        if self._stuck(reply):                     return "no_progress"
        return None

    def _stuck(self, reply) -> bool:
        fp = json.dumps([(c.name, c.args) for c in reply.tool_calls], sort_keys=True)
        self.fingerprints.append(fp)
        return self.fingerprints[-6:].count(fp) >= 3        # 近 6 步重复 3 次

    # ── 执行层：校验 → 授权 → 执行 → 记账 ───────────────────
    def dispatch(self, call) -> dict:
        if call.name not in self.tools:                    # 工具不暴露 = 最硬的护栏
            return {"ok": False, "error": f"未知工具 {call.name}，可用：{list(self.tools)}"}
        self.authorize(call)                               # 权限在执行层，不在提示词
        try:
            return {"ok": True, "data": self.tools[call.name](**call.args)}
        except Exception as e:                             # 错误压缩：一行讲清
            return {"ok": False, "error": f"{type(e).__name__}: {e}"}

    def authorize(self, call):
        if call.name in WRITE_TOOLS and not str(call.args.get("path", "")).startswith(str(self.workdir)):
            raise PermissionError(f"越界写入：{call.args.get('path')}")

    # ── 主循环 ────────────────────────────────────────────
    def run(self, goal: str) -> str:
        self.log.append({"kind": "input", "message": {"role": "user", "content": goal}})

        while True:
            reply = self.llm(self.render(), tools=list(self.tools))   # 视图，不是日志
            self.budget.tokens += reply.usage.total_tokens
            self.log.append({"kind": "assistant", "message": reply.as_message()})

            if not reply.tool_calls:
                reason = self.should_stop(reply)
                if reason: return self.finalize(reason, reply.text)
                continue

            for call in reply.tool_calls:
                res = self.dispatch(call)
                self.log.append({"kind": "result", "id": call.id, "content": json.dumps(res),
                                 "message": {"role": "tool", "tool_call_id": call.id,
                                             "content": json.dumps(res, ensure_ascii=False)}})
                self.budget.tokens += count_tokens(res)

            reason = self.should_stop(reply)
            if reason: return self.finalize(reason, "")

    def finalize(self, reason: str, text: str) -> str:
        (self.workdir / "run.json").write_text(json.dumps(self.log, ensure_ascii=False, indent=2))
        return f"[stop={reason}] {text}"
```

读完这段代码，可以对照着看几个设计取舍，它们都是前文的直接推论：

| 代码里的选择 | 对应的原理 |
| --- | --- |
| `render()` 与 `log` 分离 | 执行状态 ≠ 发给模型的上下文。日志是事实，上下文是**视图**——同一个日志可以渲染出不同的上下文（全量、压缩后、只留摘要） |
| `compact()` 在每轮调用前跑 | 上下文治理不是一次性的，是**每一次调用前**都要做的动作 |
| `check_stop()` 独立于循环体 | 终止权归 harness。五类信号并列，任何一类触发即停 |
| `dispatch()` 里先 `authorize()` 再执行 | 权限在执行层，不在提示词里 |
| `artifacts/` 里的文件 | 窗口会清空，磁盘不会。大结果落盘 + 指针，是 L1 压缩的实现形态 |

这个骨架可以直接扩展出生产版本：把 `log` 换成数据库表、给 `dispatch` 加幂等键、把 `compact` 升级成四级管线、给 `check_stop` 加无进展检测。但骨架的形状不需要变——**好的 harness 结构上都很朴素，复杂度在每一层的实现质量里**。

---

## 12. 长任务的失忆问题

有一个现象值得单独讲，因为它是很多人踩过的坑：**压缩次数越多，Agent 越糊涂**。

原因不复杂。每次有损摘要都在丢信息，而「丢了什么」往往在当时看不出来——三轮之后模型突然开始重复一件早就做过的事，因为「做过并且失败」这件事被摘要掉了。更糟的是摘要会**层层叠加**：第 25 次压缩时，它读到的是前 24 次摘要的摘要。

> [!note] 一个诊断经验
> 如果你的会话已经压缩到第 3 次以上，而且任务还没完成，那通常不是压缩算法的问题，是**任务从一开始就不该由单个 Agent 承担**。频繁压缩是症状，「没有结构性分工」才是病因。

对应的做法有三条，都可落地：

- **提前压缩，而不是压到极限。** 在填充度 60–70% 时手动触发，摘要质量明显更高——那时模型还处在「清晰」状态，记得住细节的分量。等到 95% 再压，它已经在 dumb zone 里，摘要出来的东西自然失真。
- **压缩后换会话，不换任务。** 把当前状态写进 `NOTES.md`，开新 session 从笔记继续。这比在同一个被压扁的上下文里硬撑要好得多。
- **把静态知识从提示词里挪出去。** `CLAUDE.md` / `AGENTS.md` 一旦膨胀到几千 token，它就变成了每轮都在交的固定税。更好的形态是一个 `learnings/` 目录，让 Agent 用 grep 按需取。

---

## 13. 同一套装置，三种用法

harness 这个概念之所以在 2026 年变得核心，还有一个不太被讨论的原因：**它是训练和评测的基础设施**。

| 场景 | harness 的角色 | 关键差异 |
| --- | --- | --- |
| **推理** `inference` | 服务一个用户，跑一条路径，结束即止 | 优化目标是**体验与成本**。失败了用户会重试，所以容错策略可以激进 |
| **评测** `eval` | 固定场景、固定 harness，只换模型，记录指标 | 优化目标是**可比性**。harness 必须冻结——换 harness 等于换考卷，分数就没有意义 |
| **训练** `rollout` | 并行跑成千上万条轨迹，把结果反馈回去更新权重 | 优化目标是**信号质量**。harness 决定了模型见到什么样的世界，也就决定了它会学到什么 |

这里有一个非常重要的不对称：**推理阶段改错了，改个提示词重新部署就行；训练阶段改错了，得重新训练。** 所以训练侧的 harness 设计必须格外保守——你在教模型「世界长什么样」，而不只是在调一次体验。

### 共同演化，和过拟合的风险

模型和 harness 是共同演化的。一个模型如果在某种特定的工具格式上训练过很久，它在那个 harness 下会表现得异常好——但这不完全是「更聪明」，可能是**对特定接口过拟合**。换一套 harness，同一个模型可能立刻退化。

这解释了两件常被误读的事：**为什么榜单分数不能直接迁移到你的产品**（考卷不同），以及**为什么同一个模型在 A 产品里惊艳、在 B 产品里平庸**（马具不同）。它不是模型能力的问题，是适配的问题。

---

## 14. 失败模式图鉴

按发生率排序：

| 失败模式 | 症状 | 根因与修法 |
| --- | --- | --- |
| **上下文腐坏** | 前期正常，第 15 步之后开始重复、忘约束、答非所问 | 填充度过高。→ 提前压缩、拆子 Agent、把静态知识挪出提示词 |
| **工具结果淹没** | 一次 grep 之后模型开始胡说，因为它只看到了半屏结果的开头 | 工具无上限。→ 输出加硬上限 + 落盘 + 指针，返回结构里带分页游标 |
| **无进展循环** | 反复改同一个地方，每次报错几乎一样，时间线性流逝 | 缺少进展检测。→ 动作指纹 + 重复阈值 + 强制纠偏消息 |
| **虚假完成** | 模型说「已完成」，但测试没跑或跑挂了 | 终止权在模型手里。→ 独立验证点，验收标准可执行化 |
| **错误累积** | 一次失败的假设没被清掉，后面十步都在它的基础上推理 | 错误原文太长、没人压缩。→ 错误摘要化，成功后清掉失败噪声 |
| **状态分裂** | 重启后 Agent 重复执行已有副作用的操作 | 执行状态与业务状态两份。→ 统一事件日志 + 幂等键 |
| **权限幻觉** | 提示词说「别删文件」，它删了 | 用建议当护栏。→ 工具不暴露 / 执行层拒绝 |
| **工具税** | 还没开始干活，已有 8k token 被工具定义占掉 | 工具太多。→ 延迟加载、合并、砍掉重叠的 |

### 关于「错误压缩」的一个细节

12-Factor Agents 里 Factor 9 讲的是「把错误压缩进上下文」。听起来像小事，但它是最常见的累积性故障来源。

反例是把整个 stack trace 原样塞进去——三十行 Python traceback 里，模型能用的信息只有最后一行和中间一层的函数名，其余全是噪声，而且会永久留在上下文里。

正例是压成一句话：`KeyError: 'user_id' at services/auth.py:42 — payload 里没有 user_id 字段（上游 schema 变更？）`。这一行同时给出了**什么错了、在哪、可能的成因**，二十来个 token。而且如果连续失败后终于成功，**应该把那段失败噪声清掉**——留着只会让模型在后续决策里过度谨慎。

---

## 15. 设计清单

这份清单不是功能列表，是**设计决策的检查表**。每一项都应该有一个明确的答案，而不是「到时候看」。

- [ ] **上下文预算是多少？超了按什么顺序让路？**
      明确一个数字（不是「窗口大小」），以及超预算时先砍什么：旧工具结果 → 旧对话 → 摘要 → 硬截断。
- [ ] **工具的输出上限写在哪一层？**
      必须在工具内部，不能依赖模型传 limit。默认值要足够小。
- [ ] **什么信号会让循环停下？五类都有吗？**
      显式完成、预算耗尽、无进展、致命错误、人工中止。缺任何一类都会在某个场景里跑飞。
- [ ] **「完成」由谁判定？**
      如果答案里有模型，那就还需要一个 harness 侧的独立验证点。
- [ ] **中断之后能不能原地恢复？**
      杀进程试试。如果恢复后重复执行了有副作用的操作，说明缺幂等键。
- [ ] **沙箱的实际能力被声明了吗？**
      文件、网络、进程、凭证、保留策略——五个维度各自是什么，不能只写一个 `sandbox`。
- [ ] **哪些动作必须人工点头？**
      并且：等待审批时状态存在哪？超时怎么处理？
- [ ] **出了问题怎么复盘？**
      能不能把一个 run 的事件流重放出来，走一遍完全相同的路径。
- [ ] **外层 harness 归谁维护？**
      `AGENTS.md`、skills、hooks 是团队资产，需要评审和版本管理，不然十个人十份规范。

### 最后：一句话版本

> 最好的 Agent 不是用最强的模型造的，是用最贴合任务的 harness 造的。
> —— Sydney Runkle（LangChain）, *The Anatomy of an Agent Harness*

回到开头那个实验。它最动人的地方不在于三倍提升，而在于它证明了一件更根本的事：**在模型能力给定的前提下，还有一大块性能没有被释放出来，它藏在「你怎么让模型伸手」这件事里。**

模型会继续变强，有些今天必须由 harness 补的能力，明天会内化进权重。但有三件事不会消失：上下文永远是稀缺的注意力预算；执行永远需要确定性的边界；结果永远需要独立于模型叙事的验证。这三件事构成了 harness 的恒久内核，也是它被称作「工程」而不是「技巧」的原因。

换句话说：舞台不会因为演员变强而消失。它只会需要重新设计。

---

## 参考

- SWE-agent, *Agent-Computer Interfaces Enable Automated Software Engineering*, arXiv 2405.15793, NeurIPS 2024
- Anthropic, *Effective Context Engineering for AI Agents*
- Anthropic, *Harnesses for Long-Running Agents*（初始化 Agent + 增量 Agent 交接模式）
- LangChain, *The Anatomy of an Agent Harness*（Vivek Trivedy / Sydney Runkle）
- HumanLayer, *12-Factor Agents*（Factor 3 / 5 / 8 / 9 / 10）
- Martin Fowler 站点关于 inner / outer harness 的讨论