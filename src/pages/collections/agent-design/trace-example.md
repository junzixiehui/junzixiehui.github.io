---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 设计 · 日志模型 · 可观测性"
order: 7
previous: observability
next: testability
---

# Agent 设计 · 日志模型 · 可观测性

> 通用示例：以稳定标识关联会话、执行、模型轮次和步骤，记录动作、状态与回执。

---

## 一、为什么 Agent 系统的可观测性是个难题

传统服务的日志是"动作流"：请求进来了、调了哪个接口、返回什么、耗时多少。人类写的代码，每一行都有确定性的意图，日志只需要记录**发生了什么**。

Agent 系统完全不同。一次执行的真实过程是：

```
用户输入 → LLM 思考 → 调工具 → 看结果 → 再思考 → 再调工具 → … → 输出
```

这里有三个传统日志模型覆盖不了的要素：

1. **推理不可见**：LLM 每一步决策的"理由"藏在思考内容里，不落下来就永远丢了；
2. **上下文是变量**：同一个 Prompt，注入了不同的记忆/知识/工具清单，行为就完全不同——只记输入输出，回答不了"AI 当时到底看到了什么"；
3. **人是流程的一部分**：Agent 会中途停下来问用户（门控）、等审批，用户的回答本身就是执行时间线的一等公民，不是"外部事件"。

设想一个文档处理 Agent 最初只记录 Trace → Turn → Step。用一次含人工确认和工具重试的虚构执行检验这套模型，会暴露四个问题：

| # | 问题 | 真实表现 |
|---|------|---------|
| 1 | **缺"会话"层** | 用户视角"一场协作做到目标达成"没有容器，多次追问、审批决策无处归属 |
| 2 | **缺"一次输入"分段** | 输出格式校验失败后的重试（rephrase）、门控回答后的继续，全被吞进同一个 Trace，无法独立记账归因 |
| 3 | **Step 借用通用事件表** | 与业务事件混表，靠 event 字段区分，线上已出现"幽灵 Step"（工具名为空、内容只剩"调用 "两字） |
| 4 | **证据链断裂** | 上下文注入无快照、压缩后原文丢失、toolOutput 原样落库（`.env`、token 会泄进数据库） |

一句话总结：**不是日志不够多，是日志的"结构"回答不了 debug 时真正要问的问题。**

---

## 二、四层模型：Session ⊃ Trace ⊃ Turn ⊃ Step

### 2.1 一个例子讲清四层

假设你对 Agent 说："帮我优化这个页面的加载速度"。这场协作可能是：

```
📦 Session「优化页面加载速度」—— 一场目标级协作
│
├── 📄 Trace #1（trigger: user_input）
│   你："帮我优化这个页面的加载速度"
│   AI 思考 → 分析代码 → 输出方案
│   └── 🔄 Turn 1
│       └── 🔹 think / tool_call(ls) / tool_call(read) / think
│
├── 📄 Trace #2（trigger: gate_answer）
│   AI 反问："优化方向偏好视觉体验还是首屏指标？"（ask_user 门控）
│   你回答："首屏指标优先"
│   └── 🔄 Turn 2
│       └── 🔹 user_answer / tool_call(edit) / tool_call(bash)
│
└── 📄 Trace #3（trigger: rephrase）—— 输出格式校验失败，注入重试指令
    └── 🔄 Turn 3
        └── 🔹 think（直接产出合规 JSON）
```

四层的边界定义：

| 层 | 边界 | 一句话 |
|----|------|--------|
| **Session** | 一场目标级协作（从开始到目标达成/中止） | "用户和 AI 一起干了一件事" |
| **Trace** | 用户一次输入 → 输出完成 | "AI 被叫起来干活的一次" |
| **Turn** | 模型的一次循环（Think → Act → Observe） | "模型转了一圈" |
| **Step** | Turn 内一次原子交互 | "模型干了一个动作" |

### 2.2 为什么 Trace 的边界是"一次输入"而不是"一次任务"

这是本次重构最重要的概念修正。旧模型把 Trace 等同于 Task（一次任务执行），实践中发现：

- **重试归因失效**：输出校验失败 → 注入 rephrase 指令 → 再次生成，本质是"第二段输入"，混在原 Trace 里，你分不清哪段 token 花在失败产物上；
- **门控记账失效**：ask_user 挂起期间用户回答了，继续执行的内容和之前属于两段完全不同的上下文语义；
- **成本拆账失效**：一次执行 5 万 token，其中 3 万是重试烧掉的——旧模型看不出来。

所以 Trace 的 `trigger` 字段是一等公民：`user_input`（用户输入）/ `rephrase`（格式重试）/ `gate_answer`（门控回答后继续）/ `auto_retry`（自愈重试），并通过 `parentTraceId` 形成重试链。**每次"有人说话了"就切一段 Trace**——不管说话的是用户还是系统。

### 2.3 每一层的核心字段

**Session —— 大宽表汇总（列表页免 JOIN）**

```typescript
interface AgentSession {
  scene: 'execution' | 'draft' | 'decompose' | 'recommend';  // 业务场景
  runId?: string;           // 关联执行平台（工作流运行）
  model: string;            // 模型快照
  gitBranch?: string;       // 环境快照（可复现性）
  gitCommit?: string;
  // 汇总账本
  traceCount: number;
  turnCount: number;
  totalPromptTokens: number;
  totalCompletionTokens: number;
  humanInterventionCount: number;  // ★ 人工介入次数（评测核心指标）
  status: 'running' | 'done' | 'failed' | 'aborted' | 'interrupted';
}
```

**Trace —— 输入输出双轨 + 独立账本**

```typescript
interface AgentTrace {
  trigger: 'user_input' | 'rephrase' | 'gate_answer' | 'auto_retry';
  attempt: number;
  parentTraceId?: string;    // 重试链
  userInput: string;         // UI 展示原文
  userApiContent?: string;   // ★ 实际发给模型的（含注入/改写）—— 双轨
  output?: string;
  contextSnapshotId?: string;  // → 上下文快照
  promptTokens: number;      // 本段独立记账
  durationMs: number;
  status: 'running' | 'success' | 'failed' | 'stopped' | 'waiting_input';
}
```

**Turn —— 模型循环的账本与计时**

```typescript
interface AgentTurn {
  turnNumber: number;
  thinkDurationMs: number;   // 思考耗时
  toolDurationMs: number;    // 工具耗时
  timingSource: 'engine_event' | 'aggregated';  // ★ 计时来源（埋点 or 推算）
  promptTokens: number;      // 增量 token（turn_end 事件口径）
  finishReason: 'end_turn' | 'tool_use' | 'need_input';
}
```

**Step —— 时间线的原子成员（七种类型）**

```typescript
type StepType = 'think' | 'tool_call' | 'skill_call' | 'user_answer'
              | 'retry' | 'compression' | 'error';
// ★ user_answer 是一等公民：用户的回答/审批决策是时间线的成员，不是外部事件
```

---

## 三、四个关键设计决策

1. **上下文快照**记录任务版本、证据引用、约束和可用工具。
2. **呈现与执行分离**。分别记用户提交的文本及发送给模型的上下文版本，用运行标识关联。
3. **最小化记录**。敏感字段在写入前处理，大对象按访问权限独立保存，列表只保留摘要。
4. **保留压缩证据**。记录压缩前后的消息版本与摘要，使审阅者能区分当轮模型可见的材料。

## 四、常见问题与验证

检查工具缺失、用户答复漏记、超时未关闭、重复事件、父子关联丢失和日志时序错乱。用确定性替身构造每种情况，校验运行状态和可回查的证据。

## 五、通用案例：带确认的周报生成

读取本周资料后，发现会议纪要缺失。运行进入等待，系统记录缺失事项与关联请求。用户补齐后，记录确认事件，再启动模型轮次生成摘要。结束时，报告关联引用来源和对应执行步骤。人工等待与模型计算分别计时。

## 六、存储设计

为会话、运行、轮次和步骤设置稳定标识。状态变更和工具回执追加记录，用运行标识和时间索引串起查询。按对象权限治理证据和日志访问，并制定留存期限。

## 七、可迁移的设计原则总结

如果只带走五条经验：

1. **先定义"要能回答什么问题"，再设计日志结构**。我们列了五个消费方（debug / 复盘 / 评测 / 沉淀 / 成本运营），每个字段都要能对应到至少一个问题，不为"可能有用"存字段；
2. **Trace 边界 = 一次输入，不管输入来自谁**（用户/重试指令/门控回答）。这是成本归因和重试归因的基石；
3. **上下文快照与输入输出同等重要**。没有 ContextSnapshot，"AI 为什么这么做"永远只能靠猜；
4. **人是时间线的一等公民**。把 user_answer 做成 Step 类型而不是外部事件，人工介入频率、介入位置才可量化——这是自进化闭环的燃料；
5. **观测层必须比业务层更健壮**：写入全程防御、启动清扫僵尸状态、枚举映射显式穷举。观测挂了没人看观测，所以它不能挂。

---

## 附：一句话记住四层

> **Session 是一场仗，Trace 是一道命令，Turn 是一次冲锋，Step 是一个动作。**
> 打完仗要能复盘到每一个动作——这就是 Agent 可观测性的全部。
