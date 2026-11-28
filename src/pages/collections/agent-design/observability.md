---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 日志模型与可观测性设计指南（通用版）"
order: 6
previous: planning
next: trace-example
---

# Agent 日志模型与可观测性设计指南（通用版）

> 当 Agent 替你做了 90% 的工作，你必须能回答剩下 10% 的问题：**"它为什么这么做？"**
>
> 这是一篇面向所有 Agent 系统的日志模型设计指南：不绑定任何框架、任何语言、任何产品。无论你在用 LangChain、Claude Agent SDK、OpenAI Agents SDK，还是自研 Agent 引擎，只要你需要回答"Agent 到底干了什么"，这篇文章的方法论都适用。

---

## 一、Agent 系统的可观测性，难在哪

传统服务的日志是**动作流**：请求进来、调用哪个接口、返回什么、耗时多少。人类写的代码每一行都有确定性意图，日志只需要记录"发生了什么"。

Agent 系统的执行过程则是一条**思考流**：

```
用户输入 → LLM 思考 → 调工具 → 看结果 → 再思考 → 再调工具 → … → 输出
```

这条流上有四个传统日志模型覆盖不了的要素：

1. **推理不可见**：LLM 每一步决策的"理由"藏在思考过程里，不落下来就永远丢了。事后复盘时，你面对的只是一个"结果"，无法知道它跳过了什么、犹豫过什么、放弃了什么；
2. **上下文是变量**：同一个 Prompt，注入不同的记忆、知识、工具清单，行为就完全不同。只记输入输出，永远回答不了"AI 当时到底看到了什么"；
3. **人是流程的一部分**：Agent 会中途停下来问用户、等审批。用户的回答是执行时间线的一等公民，不是"外部事件"。把人排除在日志之外，时间线就是断的；
4. **失败会自我修复**：Agent 系统普遍带重试机制——输出格式校验失败注入重试指令、自愈策略自动重跑。这些"第二次尝试"如果和首次尝试混在一起记录，你既算不清成本，也归因不了失败。

一句话总结大多数团队踩过的坑：**不是日志不够多，而是日志的"结构"回答不了 debug 时真正要问的问题。**

一个典型场景。用户说："帮我优化这个页面。"Agent 干了 3 分钟、花了 8 万 token、调了 20 次工具，最后改坏了另一个功能。用户问"它为什么动那个文件"，你打开日志——只有一堆工具调用的输入输出堆在一起，没有思考、没有分段、没有上下文快照。**这种日志等于没有。**

---

## 二、业界现状：先站在别人的肩膀上

在动手设计之前，值得知道业界已经走到了哪一步：

| 方案 | 思路 | 局限 |
|------|------|------|
| **OpenTelemetry GenAI 语义约定** | 定义了 `gen_ai.system`、`gen_ai.prompt`、`gen_ai.completion` 等 Span 属性，走标准 OTel 链路 | 目前主要覆盖"一次模型调用"粒度，多轮 Agent 循环、人工介入、上下文注入等概念还在演进中 |
| **LangSmith / Langfuse / Braintrust** | 云端评测与追踪平台，按 trace → span 组织 LLM 调用链 | 强在"训练与评测闭环"，但"会话级目标管理""人机协作时间线"需要自己补 |
| **各家 Agent SDK 自带 transcript** | 记录消息数组与工具调用往返 | 面向"给模型回放"设计，不是面向"给人复盘"设计——格式适合喂回 LLM，不适合人读，也不含快照、脱敏、成本分段 |

这些方案共同回答了"记录什么"（prompt、completion、tool call、token 用量），但普遍缺三样东西：

- **目标层容器**：一场从开始到目标达成的完整协作，跨多次输入、多次重试；
- **上下文证据**：每次执行时的系统提示词版本、注入的记忆/知识、挂载的工具清单；
- **人的位置**：用户回答、审批决策在时间线上的显式呈现。

下面的模型就是为补齐这三样东西而设计的。

---

## 三、四层模型：Session ⊃ Trace ⊃ Turn ⊃ Step

### 3.1 一个例子讲清四层

假设你对一个编码 Agent 说："帮我优化这个页面的加载速度"。这场协作可能是：

```
📦 Session「优化页面加载速度」—— 一场目标级协作
│
├── 📄 Trace #1（trigger: user_input）
│   你："帮我优化这个页面的加载速度"
│   AI 思考 → 分析代码 → 反问澄清
│   └── 🔄 Turn 1
│       └── 🔹 think / tool_call(list files) / tool_call(read) / ask_user
│
├── 📄 Trace #2（trigger: gate_answer）
│   AI 曾问你："优化方向偏好视觉体验还是首屏指标？"
│   你回答："首屏指标优先"，Agent 继续执行
│   └── 🔄 Turn 2
│       └── 🔹 user_answer / tool_call(edit) / tool_call(run tests)
│
└── 📄 Trace #3（trigger: rephrase）—— 输出格式校验失败，注入重试指令
    └── 🔄 Turn 3
        └── 🔹 think（直接产出合规 JSON）
```

四层的边界定义：

| 层 | 边界 | 一句话 |
|----|------|--------|
| **Session** | 一场目标级协作：从开始到目标达成/中止 | "用户和 AI 一起干了一件事" |
| **Trace** | 一次输入 → 输出完成 | "AI 被叫起来干活的一次" |
| **Turn** | 模型的一次循环（Think → Act → Observe） | "模型转了一圈" |
| **Step** | Turn 内一次原子交互 | "模型干了一个动作" |

用军事比喻：**Session 是一场仗，Trace 是一道命令，Turn 是一次冲锋，Step 是一个动作。**打完仗要能复盘到每一个动作——这就是 Agent 可观测性的全部。

### 3.2 为什么 Trace 的边界是"一次输入"而不是"一次任务"

这是整个模型里最重要的概念，也是最容易设计错的地方。很多团队第一版会把 Trace 等同于 Task（一次任务执行），实践中会发现三件事失效：

- **重试归因失效**：输出校验失败 → 注入重试指令 → 再次生成，本质是"第二段输入"。混在同一个 Trace 里，你分不清哪段 token 花在失败产物上；
- **挂起记账失效**：Agent 停下来等用户回答，用户可能 10 秒后回，也可能第二天回。挂起期间与恢复后的执行属于两段完全不同的上下文语义；
- **成本拆账失效**：一次任务 5 万 token，其中 3 万是重试烧掉的——任务粒度的 Trace 看不出来。

所以正确的规则是：**每次"有人说话了"就切一段 Trace，不管说话的是用户、系统还是自愈策略。**给 Trace 一个 `trigger` 字段：

```
trigger ∈ {
  user_input    # 用户主动输入
  gate_answer   # 门控回答后的继续（用户回复了 Agent 的提问/审批）
  rephrase      # 输出校验失败后的格式重试
  auto_retry    # 自愈策略触发的自动重试
}
```

并用 `parentTraceId` 把重试链串起来。这样"第几次尝试""失败后重试花了多少"都成为可以直接查询的事实，而不是靠读原始日志推断的谜题。

### 3.3 每一层的核心字段（通用 Schema）

以下字段设计可以直接搬到任何技术栈。

**Session —— 大宽表汇总**

```typescript
interface AgentSession {
  id: string;
  goal: string;              // 目标描述（这场协作要干什么）
  scene: string;             // 业务场景标识
  model: string;             // 模型快照（不同模型行为差异巨大，必须记）
  environment?: {            // 环境快照（可复现性）
    gitBranch?: string;
    gitCommit?: string;
  };
  // 汇总账本（列表页直读免 JOIN）
  traceCount: number;
  turnCount: number;
  totalPromptTokens: number;
  totalCompletionTokens: number;
  humanInterventionCount: number;   // ★ 人工介入次数——评测的核心指标
  status: 'running' | 'done' | 'failed' | 'aborted' | 'interrupted';
  startedAt: number;
  endedAt?: number;
}
```

**Trace —— 输入输出双轨 + 独立账本**

```typescript
interface AgentTrace {
  id: string;
  sessionId: string;
  trigger: 'user_input' | 'gate_answer' | 'rephrase' | 'auto_retry';
  attempt: number;             // 第几次尝试
  parentTraceId?: string;      // 重试链
  userInput: string;           // UI 展示原文
  userApiContent?: string;     // ★ 实际发给模型的（含注入/改写）——双轨
  output?: string;
  contextSnapshotId?: string;  // → 上下文快照（见第四章）
  promptTokens: number;        // 本段独立记账
  completionTokens: number;
  durationMs: number;
  status: 'running' | 'success' | 'failed' | 'stopped' | 'waiting_input';
}
```

**Turn —— 模型循环的账本与计时**

```typescript
interface AgentTurn {
  id: string;
  traceId: string;
  turnNumber: number;
  thinkDurationMs: number;     // 思考耗时
  toolDurationMs: number;      // 工具耗时
  timingSource: 'engine_event' | 'aggregated';  // ★ 计时来源：引擎埋点 or 事后推算
  promptTokens: number;        // 增量 token（以 turn 结束事件为准）
  finishReason: 'end_turn' | 'tool_use' | 'need_input';
}
```

`timingSource` 值得多说一句：如果 Agent 引擎原生提供 turn 级事件流，计时来自 `engine_event`（精确）；如果引擎只有聚合数据，只能用 `aggregated`（推算）。**把"数据是怎么来的"记进数据本身**，是所有观测系统的基本素养——两个来源的精度不同，混在一起不做标记，跨引擎对比就会得出错误结论。

**Step —— 时间线的原子成员**

```typescript
type StepType =
  | 'think'        // 模型思考（reasoning）
  | 'tool_call'    // 工具调用
  | 'skill_call'   // 技能/子流程调用（如有）
  | 'user_answer'  // ★ 用户的回答/审批决策——一等公民
  | 'retry'        // 重试事件
  | 'compression'  // 上下文压缩事件
  | 'error';       // 异常

interface AgentStep {
  id: string;
  turnId: string;
  type: StepType;
  toolName?: string;        // tool_call 时
  input?: string;           // 摘要（全文见旁挂表）
  output?: string;          // 摘要
  reasoningSummary?: string;
  startedAt: number;
  durationMs?: number;
}
```

`user_answer` 作为 Step 类型是整个模型的点睛之笔：**用户的回答和审批决策是时间线的成员，不是外部事件。**只有这样，"人工介入发生在哪一步、介入了几次、每次介入后 Agent 的行为如何改变"才可量化。而这组数字，是后续做 Agent 评测、计算"人工介入频率"维度的唯一燃料。

---

## 四、五个关键设计决策

### 4.1 ContextSnapshot：回答"AI 当时看到了什么"

Agent 的行为 = f(输入, 上下文)。只记输入不记上下文，等于只记函数参数不记环境变量——同一个函数，环境不同，结果天差地别。

每个 Trace 关联一份上下文快照：

```typescript
interface ContextSnapshot {
  traceId: string;
  systemPromptHash: string;   // 系统提示词按 hash 去重存储（同版本提示词全库只存一份）
  memoryIds: string[];        // 注入了哪些记忆条目
  knowledgeIds: string[];     // 注入了哪些知识条目
  constraintIds: string[];    // 注入了哪些约束
  toolList: string[];         // ★ 挂载了哪些工具
}
```

三个字段值得强调：

- **systemPromptHash + 提示词版本表**：提示词是 Agent 系统里改动最频繁的"代码"。按 hash 去重存储后，任何一次历史执行都能精确关联到它当时用的提示词版本。没有这个，"改了提示词之后效果变差"这类问题无从查起；
- **toolList**：工具清单就是 Agent 的**能力边界快照**。"Agent 为什么不调某个工具"是最高频的 debug 问题之一，答案往往就是"这个工具根本不在当时的挂载清单里"。快照里有 toolList，这类问题一眼定位；
- **memoryIds / knowledgeIds**：记忆与知识注入系统上线后，"AI 为什么知道这个"会成为新问题。记 ID 而不是全文——全文太大，且 ID 可反查。

### 4.2 双轨内容：展示版 vs API 版

`userInput` 是 UI 上显示的原文，`userApiContent` 是实际发给模型的（可能经过上下文注入、指令包装、格式改写）。两轨分离后可以精确回答："用户看到的"和"模型收到的"差在哪。

这条设计在两类场景里救命：

- **排查 prompt 组装逻辑问题**：用户明明说了 A，模型却按 B 理解——比对双轨立刻发现是注入环节改写了用户输入；
- **安全审计**：用户输入里可能被拼接了系统注入的内容，双轨让这种"静默改写"无所遁形。

### 4.3 脱敏：日志不能成为泄密源

Agent 是读文件、执行命令、访问 API 的系统。一次 `read .env` 或一次带凭证的 API 调用，就可能把密钥原样落进日志数据库——然后日志数据库的权限往往比业务库松得多。

通用做法是一条脱敏管道，所有文本落库前必过：

```
正则匹配五类敏感信息：
  api-key / bearer token / password / private key / env secret

命中 → 替换为 [REDACTED:类型:指纹前8位…]
```

保留类型和指纹前缀的目的是**可比对不可还原**：你能确认"两次日志里出现的是同一个 token"，但拿不回原文。

### 4.4 大对象分离：旁挂表 + 截断标记

Agent 工具的输出经常是灾难级大对象：一次文件读取 3 万字、一次接口返回 200KB JSON。如果原样存在 Step 主表里：

- 主表迅速膨胀，列表查询全表扫描；
- 一次日志写入失败可能拖垮整个观测链路。

通用解法是**旁挂表（sidecar）**：

```
主表策略：文本字段截断到 N 字符（经验值 5000），超长部分写入 大对象存储 表
旁挂表：  payloadId → 完整内容，按需懒加载
主表标记：payloadTruncated: true + payloadRef: id
```

时间线渲染只读主表摘要，点开单条详情才查旁挂表。列表永远轻，详情永远全。

### 4.5 压缩原文留存：对抗上下文压缩的"历史蒸发"

长会话的 Agent 普遍会触发**上下文压缩（compaction）**：上下文逼近窗口上限时，把历史对话替换成摘要。压缩本身是必要且正确的——问题在于，**压缩前的那段原文一旦丢掉，就永远无法复盘"压缩前 AI 到底知道什么"**。

而"压缩前知道什么"恰恰是理解 Agent 长会话行为的关键：为什么它忘了某个约束？为什么它重复做了一件事？大概率都是压缩的锅。

通用方案：在压缩发生的**一瞬间**（此时原文还在内存里）抓取全文 → 暂存队列 → 在时间线上写一个 `compression` Step（只记摘要：压缩前后 token 数）→ 原文完整转存旁挂表，按需加载。

压缩发生时原文还在手上，错过这个瞬间就没了——**这是整个日志模型里唯一一个"不可重试"的采集时机**。

---

## 五、常见陷阱清单

以下陷阱来自多个 Agent 团队的共性经验，每一条都真实发生过。

### 陷阱一：观测写入打断主流程

**现象**：观测层一个写入异常（外键约束失败、字段超长），直接把 Agent 主执行链路打崩。本来只是"看不到日志"，现在变成"任务失败"。

**原则**：观测是横切关注点，**它的故障半径必须被限制在观测自身**。所有观测写入一律 try/catch + 告警日志，失败不抛出。类比：监控探针拖垮业务进程，是最经典的反模式——观测挂了没人看观测，但观测不能把业务一起带挂。

### 陷阱二：装饰器只装饰了一条路径

**现象**：给"向用户提问"的回调做了观测包装（挂起时标记状态、回答时记录 Step），上线后一切照常，但观测数据全空。排查发现：这个包装只挂到了事件绑定层，而工具执行走的是另一条注册路径，那里挂的还是裸回调。

**原则**：横切能力（观测/埋点/重试）必须验证**所有消费路径**都经过它，而不是"编译通过、主链路能跑"。多注册入口是 Agent 框架的常态，装饰器盖不全就等于没盖。

与之相关的孪生陷阱：**工具白名单的静默排除**。很多框架的 `tools` 参数一旦提供就变成白名单——不在名单里的工具不报错、不告警，只是**永远不被调用**。每个新增工具都要做一次"可达性验证"：跑一个最小用例，确认工具真的能被调到。

### 陷阱三：枚举映射的 default 分支变成垃圾场

**现象**：Step 类型映射函数的 `default` 分支返回 `error`。后来新增一种 Step 类型忘了加映射——正常数据落库后变成空荡荡的 error 记录，内容全丢，还污染了错误统计。

**原则**：`default` 不该兜底成"错误"。要么显式穷举所有合法值（编译期保证），要么 default 落入 `unknown` 并打告警。**"我没见过这个类型"和"这是一个错误"是两件事**，混淆它们会让你既丢数据又误报。

### 陷阱四：内存态与持久态的生命周期不一致

**现象**：Session 的终态由内存中的 tracker 对象驱动写入。进程重启（部署、崩溃、热重载），内存对象消失，数据库里的 Session 永远卡在 `running`。列表页上一排"僵尸会话"，统计口径全部失真。

**原则**：凡是"内存对象驱动持久化状态机"的设计，必须处理进程死亡。标准方案是**启动清扫（startup sweep）**：服务启动时把所有遗留的 `running` 状态标记为 `interrupted`，附上原因。这是分布式系统"崩溃恢复"的最小实现，Agent 观测层不能豁免。

### 陷阱五：同名概念的时长算串了

**现象**：Trace 的时长计算写成了 `now - session.startedAt`（用了会话开始时间）。第一个 Trace 恰好与 Session 同时开始，数字"看起来对"——直到出现第二个 Trace（重试/门控继续），时长才暴露错误。

**原则**：存在"多个同名概念"（Session 时长 / Trace 时长 / Turn 时长）时，字段命名必须携带归属（`traceStartedAt`），且测试要覆盖**非首个实例**的场景。第一个实例总是"碰巧正确"，bug 全藏在第二个之后。

### 陷阱六：挂起状态没有中间态

**现象**：Agent 停下来等用户回答时，状态仍然是 `running`。对用户来说没差别，但对评测系统来说天差地别：Agent 干了 30 分钟，其中 25 分钟在等人——等待时间被计入了"执行效率"，Agent 替人背了锅。

**原则**：为"等待外部输入"设计显式状态 `waiting_input`，与 `running` 区分。这不只是一个状态枚举值，它是"人工介入频率""纯执行时长"这些评测指标能算准的前提。

---

## 六、存储设计速览

六张表，各司其职，可以直接作为任何技术栈的建表参考：

```
会话存储       会话大宽表（汇总账本，列表页直读免 JOIN）
agent_traces         输入段（trigger / attempt / parentTraceId 重试链 + 双轨内容）
agent_turns          模型循环（计时 + 增量 token + timingSource）
agent_steps          时间线原子（七类 Step + 摘要字段）
大对象存储        大对象旁挂（超长 input/output + 压缩原文，懒加载）
上下文快照存储    上下文快照（+ 提示词版本存储 表按 hash 去重存提示词）
```

三个进阶设计：

- **摘要层**：Step 同时存全文和摘要（`input_summary` / `output_summary` / `reasoning_summary`），列表渲染只读摘要。观测 UI 的第一原则是"一眼可读"——让工程师第一眼看到的是"改了 3 个文件、跑了测试、失败 1 次"，而不是 3 万字的原始输出；
- **displayKind 下沉到数据层**：每个 Step 带渲染形态标记（terminal / diff / card / collapsible），前端按标记渲染而非自己猜。**渲染策略存数据，换 UI 不用重新标注**——这是让日志"给人读"的关键一跃；
> 通用设计应按工作状态、权限与输入输出划定职责，并用可回放任务检查边界。

---

## 七、设计原则总结

如果只带走六条经验：

1. **先定义"要能回答什么问题"，再设计日志结构**。列出日志的消费方（debug / 复盘 / 评测 / 沉淀 / 成本运营），每个字段都要能对应到至少一个问题。不为"可能有用"存字段——存了没人查的字段只会拖慢写入和查询；
2. **Trace 边界 = 一次输入，不管输入来自谁**（用户 / 重试指令 / 门控回答 / 自愈策略）。这是成本归因和重试归因的基石；
3. **上下文快照与输入输出同等重要**。没有 ContextSnapshot，"AI 为什么这么做"永远只能靠猜。而它错过的采集时机（如压缩瞬间）不可重试；
4. **人是时间线的一等公民**。把 user_answer 做成 Step 类型而不是外部事件，人工介入的频率和位置才可量化——这是 Agent 评测与自进化闭环的燃料；
5. **观测层必须比业务层更健壮**：写入全程防御、启动清扫僵尸状态、枚举映射显式穷举、工具可达性逐一验证。观测挂了没人看观测，所以它不能挂；
6. **为"给人读"而设计，而不只是"给系统存"**：摘要层、displayKind、脱敏指纹、分段账本——所有这些都是在把日志从"数据堆"变成"证据链"。

---

## 附：一张图记住四层

```
Session  一场仗    ── 目标级协作，汇总账本，人工介入计数
  Trace  一道命令  ── 一次输入，trigger 分段，重试链，独立记账
    Turn  一次冲锋 ── 模型一循环，计时+token，timingSource
      Step  一个动作 ── 时间线原子，七类成员，人是一等公民
```

> 打完仗要能复盘到每一个动作——这就是 Agent 可观测性的全部。
