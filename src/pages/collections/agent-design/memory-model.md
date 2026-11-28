---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 记忆模型领域设计（终稿）"
order: 11
previous: memory
next: memory-hindsight
---

# Agent 记忆模型领域设计（终稿）

本文用一个示例模型说明 Agent 记忆如何从证据走到决策。审批门、状态与数值阈值均是示例设计，可按应用的风险和规模调整。

[上篇：架构与实体](#memory-architecture) · [中篇：关系与治理](#memory-governance) · [下篇：生命周期与验证](#memory-lifecycle)

<h2 id="memory-architecture">上篇 · 架构与实体</h2>

---

## 〇、业务价值与设计立场

### 0.1 记忆系统要回答的问题

长上下文治不了失忆：长上下文解决"这一次请求能带多少材料"，长期记忆解决"跨越很多次交互之后，什么值得留下、怎样更新、何时再想起来"。检索（RAG）也不够——RAG 的数据是静态文档，而记忆的数据是**活的**：会重复、会矛盾、会过期、会被要求删除。

用一个例子说明检索之外的四个问题。用户先说「我现在主要用深色模式」，后说「最近眼睛不舒服，暂时换成浅色模式」，然后问「我现在偏好什么界面主题」：

1. 哪句话是**原始证据**？
2. 哪个偏好在**现在有效**？
3. 追问"之前呢"，还能**还原历史**吗？
4. 新信息**为什么替代**旧信息，能解释吗？

这四个问题的答案就是本文的领域模型：原始证据（RawEvent + EvidenceLink）、现在有效（双时态 + 状态机）、还原历史（supersede 版本链）、可解释替代（治理审计）。

由此，一个可持续的个人 Agent 记忆系统需要五种能力，全部映射到本文实体与流程：

| 能力 | 落地 |
|---|---|
| 经历：保留原始事件，不只留模型总结 | RawEvent（不可变） |
| 提炼：拆成可判断、可更新的原子事实 | Claim |
| 理解：从多条事实形成观察与稳定心智模型 | Observation / MentalModel |
| 唤起：按问题、主体、时间和预算找回记忆 | 读路径环 + ContextPacket |
| 修正与遗忘：新证据替代旧认知，低价值记忆退出 | supersede 链 + 维护环 + 遗忘门 |

### 通用设计说明

> 通用示例：保存可追溯的证据及适用范围，提炼后按相关性检索，过期或冲突的信息由治理规则处理。

| 档 | 内容 |
|---|---|
| **采纳** | 双通道架构、Claim 原子断言（SPO+槽位）、证据链、supersede 版本链、双时态、状态机、conflict_key 确定性冲突、AdmissionPolicy 准入、Observation/MentalModel 派生层、Policy 统计信用与试用期、衰减/TTL/归档/墓碑、后台 Worker 维护、召回意图路由 |
| **验证** | 两条记录给出不同的报告截止时间。保留观察时间与有效时间，用替代关系标出旧判断何时失效，并分别查询当前值和历史值。 |
| **按需扩展** | 领域专用槽位由应用定义；有并发写入时用版本比较拒绝陈旧更新；多种接入方式共享同一套准入和可见性判断。 |

### 0.3 设计原则

1. **证据驱动** —— 无来源不落库，任何 active 记忆可沿证据链追溯到 RawEvent（I1）。证据链是机器记忆少数可以天然做得比人更好的地方（人有源记忆错误，机器没有理由继承）。
2. **要义与原文分离** —— 认知科学 fuzzy-trace theory：人逐字痕迹几小时衰减，长期留下的是要义。**Claim 存要义用来思考，RawEvent 存原文用来举证**。放弃逐字复读换来可比较、可更新、可泛化，原文兜底可验证。
3. **双通道分离** —— 世界事实与做事经验不揉成同一种记忆文本：**事实会被新证据纠正，经验会被反馈强化或淘汰**。一条维护认知，一条积累经验——系统既解释得了为什么相信一件事，也解释得了为什么选择一种做法。
4. **原子优先** —— 最小记忆单元是原子断言，一条记忆表达一个可独立更新的内容。
5. **治理内建** —— 机器管确定性，人只守灰区门；任何 approved 变更留审计（I7）。海马体是挑剔的编辑不是录音机——选择性编码发生在写入时。
6. **闭环必须** —— 投放可度量、反馈可回流、归因链完整（I5）。
7. **业务主数据不进记忆** —— 任务状态查权威系统；记忆不是业务库的替代品，反之亦然。
8. **记忆不携带越权指令** —— 程序记忆是建议不是命令；任何权限变更暗示走 Proposal 转交对应领域（I11）。
9. **权限与有效性是硬约束** —— 读路径先过滤后排序，高分不可越 scope、不可用过期（I12）。

---

## 一、总体架构：双通道 + 治理核心

### 通用设计说明

本例在数据结构上先区分经历与认知，再分别管理事实和可复用经验。两条通道共享 Event 起点，各自维护证据和状态。

```text
事实通道（维护认知——世界是什么样）
  RawEvent 原事件 ──提炼──▶ Claim 原子断言 ──派生──▶ Observation 观察 ──固化──▶ MentalModel 心智模型

经验通道（积累经验——事情怎么做）
  RawEvent 原事件 ──组织──▶ Episode 任务级经验 ──归纳──▶ Policy 策略 ──毕业──▶ Skill 可复用做法（环节库）
                              └─ Trace 轨迹 / Reward 反馈：成功、失败和代价都有可复盘的信号
```

| 通道 | 回答的问题 | 演化规则 | 终点 |
|---|---|---|---|
| **事实通道** | 系统知道什么、凭什么相信 | 被新证据纠正（supersede / 冲突 / 撤回） | MentalModel（实体稳定画像） |
| **经验通道** | 系统会做什么、为什么这么做 | 被反馈强化或淘汰（support / gain / 连败降级） | Skill（环节库可复用能力） |

**双通道的三个关键设计决策：**

1. **偏好不设独立实体** —— 偏好折叠为 Claim 的受控槽位（`preference.*`）。偏好本质是关于用户的原子断言，和事实一样会冲突、会更新、该走同一套治理。槽位**封闭**、驱动冲突检测与保留策略；标签**开放**、只影响检索不构成冲突。
2. **"记忆"不是实体，是范畴词** —— 它被拆解为五个内容实体（Claim / Observation / MentalModel / Episode / Policy）。判别法：名词下的成员若只共享用途不共享字段与约束，它是角色/接口而非实体。模型提供 **MemoryEntry 角色契约**（§2.3）统一操作面——用"一个接口"买统一，不牺牲结构强度。
3. **工作记忆不落地** —— 当前会话上下文是读路径组装的瞬态产物（ContextPacket 值对象），不设存储实体。

### 1.2 认知科学覆盖检查

可以借用认知科学中的情景、语义与程序记忆分类，检查本例是否为不同用途保留了数据位置。这种类比用于说明职责：

| 经典分类　　　　　　 | 双通道落点　　　　　　　　　　　　　　| 说明　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　 |
| ----------------------| ---------------------------------------| --------------------------------------------------------------------------------------|
| Working 工作记忆　　 | **ContextPacket**（瞬态值对象）　　　 | 每次执行动态组装，用完即弃　　　　　　　　　　　　　　　　　　　　　　　　　　　　　 |
| Episodic 情景记忆　　| **Episode**（+Trace/Reward）　　　　　| 经验通道的载体　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　 |
| Semantic 语义记忆　　| **Claim → Observation → MentalModel** | 事实通道全链　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　 |
| Procedural 程序记忆　| **Policy → Skill**　　　　　　　　　　| 经验通道终点；Policy 是建议非命令（I11）　　　　　　　　　　　　　　　　　　　　　　 |
| Prospective 前瞻记忆 | **Proposal(type=task_creation)** 出口 | 未来要做的事是**任务**不是记忆——审批后接入任务系统，记忆系统不成为业务主数据的替代品 |

五类全覆盖，且两类不落库有明确理由（瞬态 / 属任务域）。

---

## 二、领域实体与值对象总览（DDD 视角）

### 2.1 实体 vs 值对象的判别法

> **有身份、有生命周期、可变** → 领域实体（两次修改后仍是"同一条"）
> **无身份、靠属性相等定义、不可变** → 值对象（两个内容相同的 Scope 就是同一个值）

### 2.2 领域实体（13 个，按双通道分组）

```text
【事实通道】—— 维护认知
  RawEvent 原事件 → Claim 原子断言 → Observation 观察 → MentalModel 心智模型

【经验通道】—— 积累经验
  Episode 情景（内嵌 Trace 值对象序列）→ Policy 策略 ──毕业──▶ Skill（环节库，跨域出口）

【骨架实体】—— 怎么连接和定位
  Entity 规范实体 · Relation 记忆关系 · EvidenceLink 证据链

【运营实体】—— 怎么运转和治理
  Exposure 投放 · Feedback 反馈 · Proposal 提案 · GovernanceRecord 治理记录
```

> RawEvent 是双通道共享的起点，归属事实通道侧维护（不可变），经验通道通过坐标引用它。

### 2.3 MemoryEntry：角色契约（非存储实体）

Claim / Observation / MentalModel / Episode / Policy 五个内容实体共同实现的契约：

```text
MemoryEntry {
  id, scope: Scope, status, strength, created_at,
  evidence: EvidenceLink[],        // 可溯源
  exposure 可挂载, feedback 可回流 // 闭环锚点
}
```

- **读路径组装、记忆库 UI、衰减调度器**面向 MemoryEntry 编程（统一操作面）
- **写路径准入、冲突消解、固化审批**按具体实体分治（结构强度）

### 2.4 值对象（11 个）

| 值对象 | 归属 | 一句话 |
|---|---|---|
| `Scope` | 全体实体的属性 | `global` / `project:{id}` 两层，V1 封闭 |
| `Coordinates` | RawEvent / Exposure | 执行坐标组（session/task/run/agent），至少一项非空 |
| `Trace` | Episode 内嵌 | 轨迹步 `{seq, action, observation, error_signature, value}` |
| `Alias` | Entity 内嵌 | 别名 + 证明（来源事件引用），不是裸字符串 |
| `Slot` | Claim | 受控槽位标识，封闭注册表 |
| `ConflictKey` | Claim | `(scope, subject, slot, 归一化qualifiers)` 派生键，落库为列 |
| `Qualifiers` | Claim | 时间/条件/上下文限定词 |
| `Provenance` | Relation | `deterministic / manual / approved_proposal` |
| `Tombstone` | 遗忘流程 | 删除墓碑：`{reason, deleted_at, scope}` |
| `ContextPacket` | 读路径瞬态 | 组装产物：`{entries, budget, echo_excluded}` 不落库 |
| `ContentHash` | RawEvent | 内容指纹，幂等与精确去重 |

### 2.5 聚合划分（事务边界 = 聚合边界）

| 聚合根 | 包含 | 一致性规则（单事务原子） |
|---|---|---|
| `RawEvent` | —（不可变） | 幂等键唯一 |
| `Claim` | 其 EvidenceLink | Claim 定案 + 证据链写入 + supersede + GovernanceRecord **同一事务**（I1/I7） |
| `Observation` | 其 EvidenceLink | 派生时源 Claim 集快照 |
| `MentalModel` | 其 EvidenceLink | 固化时源集快照（Observation + Claim） |
| `Episode` | Trace[]（值对象） | append-only，seq 唯一递增 |
| `Policy` | — | 统计计数更新原子；毕业时 skill 引用写入 |
| `Entity` | Alias[]（值对象） | 同类型内别名唯一指向 |
| `Exposure` | Feedback（1:1 锚定） | 一物一锚 |
| `Proposal` | — | CAS（revision+fingerprint） |
| `GovernanceRecord` | —（独立账本） | append-only，**不属于任何提案的聚合**——账本必须独立于提案生命周期 |

跨聚合一律以 id 引用（如 Relation 端点、MentalModel 的源集），不做对象导航——这是聚合间解耦的红线。

---

## 三、实体明细（属性 · 约束 · 例）

### 3.1 RawEvent 原事件 —— 不可变的证据底座

> **职责**：记录"发生过什么"，是双通道唯一的事实入口。先保存"案发现场"，再允许系统形成看法——原始对话作为不可变 Event 归档，抽取器可以升级、Claim 可以被纠正，但原始 Event 不会跟着改写。任何记忆错误都可诊断、可修复。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` | ID | — | — |
| `idempotency_key` | string | 幂等键 | **全局唯一**，重试不产生重复 |
| `scope` | Scope | `global` / `project:{id}` | — |
| `coordinates` | Coordinates | session_id / task_id / run_id / agent_id | **至少一项非空** |
| `event_type` | enum | message / tool_call / tool_result / task_end / explicit_memory / eval_report / action | 封闭枚举（action 型供经验通道组织 Episode） |
| `actor` | enum | user / assistant / tool / system | — |
| `content` | string | 原始内容**自存快照**（多模态引用对象存储） | **不引用日志表**（D12：日志按保留期清理不破坏证据链 I5） |
| `occurred_at` | datetime | 发生时间 | ISO-8601 带时区 |
| `recorded_at` | datetime | 记录时间 | 同上 |
| `content_hash` | ContentHash | 内容指纹 | — |
| `origin_class` | enum | direct_user / agent_observed / tool_output / external / imported | **必须来自宿主元数据，禁止 LLM 猜测**；写入后不可变；enforce 模式在模型调用前拦截不适来源（外部噪声、系统自说自话挡在长期认知之外） |
| `sensitivity` | enum | normal / sensitive | sensitive 内容参与提炼时需过敏感检查 |

**实体级约束**：① 业务写入只追加，物理删除走遗忘流程并记录删除标记；② `origin_class` 创建后不可变；③ 外部知识进入记忆治理时统一写入 `origin_class=imported` 的 RawEvent；④ `content` 保存经过脱敏的证据快照。原始日志与记忆写入共用同一套脱敏规则，日志归档后仍可核对断言来源。

> **例**：`{id: E1, scope: global, coordinates: {session: S1}, event_type: message, actor: user, content: "这个文件别写那么多注释，逻辑自解释就行", origin_class: direct_user, occurred_at: 2026-09-01T10:32+08:00, sensitivity: normal}`

### 3.2 Entity 规范实体 —— 主语坐标系

> **职责**：回答"这条记忆在说谁"。所有 Claim/Observation/MentalModel/Episode/Policy 的 subject 都指向它，杜绝字符串主语漂移。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` | string | 例如，两条记录给出了不同的报告截止时间。保存观察时间和有效时间，用替代关系标明旧判断何时失效。 | 全局唯一 |
| `type` | enum | person / project / tool / service / topic | 封闭枚举 |
| `canonical_name` | string | 规范名 | — |
| `aliases[]` | Alias[] | 别名，每条带证明（来源 RawEvent 引用 + 出现次数） | **同一别名在同类型内只能指向一个规范实体** |
| `external_system` / `external_id` | string? | 关联外部系统 | 预留，V1 不强制 |
| `status` | enum | active / merged | merged 时指向合并目标 |

**实体级约束（subject 守卫）**：① 路径/文件名/环境变量/类名**不得**作为 Claim 主语——否则记忆库会被技术标识符淹没；② `topic` 类型不能做 Claim 主语，只能做标签；③ 跨类型同名冲突 = 保持未解析，**禁止字符串相等兜底自动合并**；④ 身份匹配不确定时交人工。

> 通用示例：保存可追溯的证据及适用范围，提炼后按相关性检索，过期或冲突的信息由治理规则处理。

### 3.3 Claim 原子断言 —— 事实通道的核心实体

> **职责**：从 RawEvent 提取的**最小事实单元**（要义），形如"用户当前偏好浅色模式"。去情境的原子断言——离开任何一次经历都独立成立。冲突、更新、治理都发生在这一层。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` | ID | — | — |
| `scope` | Scope | global / project:{id} | — |
| `subject_entity_id` | ref→Entity | 主语 | **必须通过 subject 守卫** |
| `slot` | Slot | 受控槽位：`preference.*` / `architecture.*` / `behavior.*` / `skill.*` / `fact.*` | **槽位注册表封闭**，驱动冲突与保留策略 |
| `predicate` | string? | 自由谓词（slot 不覆盖时） | — |
| `value` | string | 断言值 | 非空；**准入检查禁止密钥/Token** |
| `qualifiers` | Qualifiers | 限定：时间/条件/项目上下文 | 参与冲突键归一化 |
| `tags[]` | string[] | 开放标签 | **只影响检索，不构成冲突** |
| `conflict_key` | ConflictKey | `(scope, subject, slot, 归一化qualifiers)` | **同 key 同时至多一个 active**（I3） |
| `valid_from` / `valid_to` | datetime? | 业务有效时间（何时为真） | 双时态之一，from < to |
| `recorded_from` / `recorded_to` | datetime | 系统记录时间（何时知道） | 双时态之二 |
| `volatility` | enum | ephemeral / stable / permanent | 决定 TTL 策略 |
| `status` | enum | candidate / canary / active / superseded / disputed / retracted / expired / archived | 状态机见 §7.6 |
| `confidence` | float | 提取置信度 | [0,1] |
| `importance` | float | 重要性 | [0,1] |
| `strength` | float | 活性强度（会衰减） | [0.1, 1.0]，曝光和使用可续命 |
| `source_authority` | enum | low / medium / high | **≤ 全部证据事件的最低权威度**（I2 反洗白） |
| `supersedes_id` | ref→Claim | 被我替代的断言 | **单链无环** |
| `extractor_version` | string | 提取器版本 | — |

**实体级约束**：① 每个 active Claim **≥ 1 条 EvidenceLink**（无证据不落库，I1）；② 同 conflict_key 新值到来 → 开冲突提案，**禁止静默覆盖**；③ 双时态区间合法（from < to）；④ 不把推断升级成事实——agent_observed 来源的断言永远是 candidate 起步。

断言表以归一化冲突键定位同范围的断言。新版本通过 `supersedes_id` 指向旧版本。写入一条迟到的纠正后，分别按事实有效时间与记录时间查询，可验证系统是否还能重现当时的回答。

> **例**：`{id: C1, scope: global, subject: person:user, slot: preference.code_style, value: "简洁、少注释、逻辑自解释", qualifiers: {}, conflict_key: "global|person:user|preference.code_style", valid_from: 2026-09-01, volatility: stable, status: candidate, confidence: 0.8, strength: 1.0, source_authority: high, evidence: [E1]}`

### 3.4 Observation 观察 —— 多断言的动态派生（事实通道中层）

> **职责**：从 ≥2 条 Claim 派生的中期理解，动态反映近期状态（如"用户近期专注记忆系统设计"）。机器自动生成、自动失效——低影响、不过门，是 MentalModel 的原料层。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` / `scope` | — | — | — |
| `subject_entity_id` | ref→Entity | 观察对象 | 必填 |
| `narrative` | string | 观察陈述 | 非空 |
| `source_claim_ids[]` | ref[] | 源断言集 | **≥ 2 条 Claim**（允许同源——动态观察快速反映近期变化） |
| `status` | enum | active / stale | 源断言撤销/被替代 → **自动转 stale，不自动删** |
| `confidence` | float | — | — |
| `refresh_policy` | enum | auto / manual | stale 后重建策略 |

**实体级约束**：① 证据经 EvidenceLink 指向 Claim，再由 Claim 追溯 RawEvent；② 后台任务自动生成和失效，无需逐条批准；③ 观察按需检索，避免短期判断进入 System Prompt 顶层。

观察与长期认知可以共用派生表，由 `kind` 区分。源断言撤回后先停止投递，再重算。需要验证撤回与重算并发时，使用旧证据启动的后台任务无法让已失效的记录重新生效。

```json
{
  "id": "O1",
  "scope": "global",
  "subject_entity_id": "person:user",
  "narrative": "示例用户近期连续审阅文档，优先核对来源和适用范围",
  "source_claim_ids": ["C5", "C6", "C8"],
  "status": "active",
  "confidence": 0.7,
  "refresh_policy": "auto"
}
```

**例（潮汐失效与重建）**：三周后用户转做前端性能优化，新断言 `C20("工作重心转前端性能优化")` supersede C5 → O1 源断言失效 → **自动转 stale（无需任何人确认）** → C6/C8 仍 active，Worker 重建为 `O1'`："用户曾深度研读记忆系统设计，当前转前端优化"。"动态速写"的含义就在于此：描述**趋势和近期状态**，潮起潮落全自动——因为低影响（只参与按需检索、不进 System Prompt 顶层），所以不需要门。

**常见误解澄清**：Observation ≠ 又一条 Claim，区别在证据结构——Claim 是原子断言（一个主谓宾），Observation 是**多 Claim 的窗口化聚合与模式归纳**：C5 只能说"某时刻在写文档"，O1 能说"近两周的专注方向"——"近两周"（时间聚合）与"工作模式以…为主"（模式归纳）是单条 Claim 表达不了的合成语义。

### 3.5 MentalModel 心智模型 —— 实体稳定画像（事实通道顶层）

> **职责**：对某实体的**长期稳定认知**（如"用户是简洁主义工程师"）。`person:user` 的 MentalModel 就是**用户画像的落点**——千人千面的数据底座，注入 System Prompt 的顶层对象。影响面最大，故形成必须过 G3 门。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` / `scope` | — | — | — |
| `subject_entity_id` | ref→Entity | 画像对象 | **必填，强绑定实体** |
| `narrative` | string | 稳定认知陈述 | 非空 |
| `source_ids[]` | ref[] | 源集（Observation + Claim 混合） | **≥ 3 条独立来源，跨 ≥ 2 个来源 RawEvent**（防单源洗白） |
| `status` | enum | active / stale / rebuilding | 源失效**级联**转 stale；重建不足量则降级为 Proposal 请求人工 |
| `confidence` | float | — | — |
| `refresh_policy` | enum | auto / manual | stale 后重建策略 |

**实体级约束**：① 形成**必须过 G3 门**（人工确认）——画像一旦形成影响所有后续执行的注入；② 撤源级联失效：源 Observation 转 stale 或源 Claim 被撤 → MentalModel 转 stale 待重建；③ 证据经 EvidenceLink 指向 Observation/Claim，层级不可跳。

**例（形成）**：几个月里，跨项目、跨时间窗的证据持续指向同一方向——Claim 侧：`C1(少注释/逻辑自解释)`、`C3(函数式优先)`、`C7(小函数)`；Observation 侧：`O2(近期偏好简洁风格)`。系统聚合出 `mental_model_consolidation` 提案，用户过 G3 门确认后落库：

```json
{
  "id": "M1",
  "scope": "global",
  "subject_entity_id": "person:user",
  "narrative": "示例用户偏好先核对文档提纲，再逐节确认论据",
  "source_ids": ["O2", "C1", "C3", "C7"],
  "status": "active",
  "confidence": 0.9,
  "refresh_policy": "auto"
}
```

**为什么它必须过门，而 Observation 不用？看注入位置就明白了**：

```text
System Prompt 顶层：  "用户是简洁主义工程师……"   ← M1，每次执行都在，影响所有后续生成
按需检索注入：        C1 / C3 / C7 / O2 ……       ← 相关时才召回
```

M1 一旦错了（如把"某项目偏好"误泛化为"全局偏好"），污染的是**每一次执行的每一次生成**——影响面决定治理强度：**影响面 × 置信度 = 治理强度**，这就是 G3 门的本质。

**例（级联失效，与 Observation 的关键差异）**：用户改口"适度注释其实更好" → `C9 与 C1 同 conflict_key → G2 裁决新值胜出 → C1 superseded → 依赖 C1 的 O2 转 stale → 依赖 O2/C1 的 M1 级联转 stale → rebuilding`——重建时剩余证据不足以支撑"简洁主义"表述，降级为 Proposal 请求用户裁决："画像是否改为'注释适度、重视可读性'？"

Observation 失效是**一步**（源撤即 stale），MentalModel 失效是**级联 + 重建参与**——站得越高，塌下来要接住的东西越多。

### 3.6 Episode 情景 —— 带时间结构的完整经历（经验通道载体）

> **职责**：记录"那次发生了什么"。与 Claim 的本质区别：**Claim 是断言，Episode 是经历**——判定法：能否脱离"哪一次"独立成立？能→Claim；必须还原成过程才有意义→Episode。冲突语义是分水岭：Claim 撞上必须分胜负（同 conflict_key 二选一），Episode 撞上只是多了一段经历（失败经历与成功经历并存不矛盾，**历史不可改写**）。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` / `scope` | — | — | — |
| `coordinates` | Coordinates | 复用 Task/Run 坐标（task_id 即 goal 来源） | — |
| `goal` | string | 这次任务要干什么 | **非空** |
| `status` | enum | open / succeeded / failed / aborted | 终态不可逆 |
| `reward` | float? | 完成质量评分 | **只能由用户或评测闭环写入，Agent 不能给自己打分** |
| `outcome_summary` | string | 结局叙事 | — |
| `traces[]` | Trace[] | 轨迹序列（内嵌值对象） | seq 唯一递增；error_signature 用于失败模式聚类 |
| `linked_claim_ids[]` | ref[] | 本次经历沉淀出的断言 | — |

可以将 Claim 和 Episode 放在独立表中。Claim 按范围、冲突键和有效期查询；Episode 按执行标识和步骤顺序查询。同次执行产生的断言通过标识关联，保留可追溯证据。

**例（成功经历 EP1）**：以下是一组虚构的社区图书馆目录案例。馆员要求添加可借状态筛选。Agent 找到了已存在的筛选组件，在改造后验证了默认排序、空结果和键盘操作。Episode 用稳定标识关联任务、运行和步骤，记录外部评测给出的 `reward: 0.85`，并保留失败后恢复的中间步骤。

三个细节：① `reward: 0.85` 只能由用户或评测闭环写入——Agent 不能给自己打分，否则经验通道的统计信用掺水；② `traces[seq=31].error_signature` 是失败模式聚类的钩子——若 5 段 Episode 的第 30 步左右都出现 `json-parse:nested-payload`，系统即知"这类任务容易在解析嵌套 payload 时摔倒"，这是 Claim 结构装不下的**过程性知识**；③ `linked_claim_ids` —— 同一次执行提炼出 C9(window 分页)/C10(过滤粒度到 DEBUG)/C11(flatMap 展平)，过程归 Episode，断言归 Claim。

**例（失败经历 EP2，同样值钱）**：`{goal: "实时更新图书归还状态", status: failed, reward: 0.3, outcome_summary: "连接频繁断开，回滚为轮询方案", traces: [{seq: 18, action: "建立 WebSocket 连接", observation: "10 秒内断连 3 次", error_signature: "ws-reconnect-storm"}]}`

**失败的 Claim 会被撤回，失败的 Episode 永远保留**——经历没有对错，只有发生过。`error_signature` 聚类出的"WS 断连风暴"模式，就是未来实时推送类任务被召回的"前车之鉴"。

### 3.7 Policy 策略 —— 带统计信用的"怎么做"（经验通道核心）

> **职责**：从多段 Episode 归纳的复用做法，回答"在什么情况下，优先采用哪种做法"。**程序记忆是建议不是命令**（I11）——注入时作为参考，永远不能自动变成有权绕过审批的规则。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` / `scope` | — | — | — |
| `trigger` | string | 触发条件 | **UNIQUE(scope, trigger)** |
| `procedure` | string | 操作程序 | 非空 |
| `boundary` | string | 适用边界（超出即不适用） | — |
| `support` | int | 支撑经历数 | 分母是 **Episode** 次数，不是断言次数 |
| `gain` | float | 累计收益 | — |
| `success_count` / `failure_count` | int | 统计计数 | — |
| `consecutive_failures` | int | 连续失败 | **≥ K → 自动降级 demoted** |
| `reliability` | float | 可靠性 | 成功率派生 |
| `status` | enum | candidate → probationary（试用期）→ stable / demoted / **graduated**（已毕业为 Skill） | **禁止从单次经历直接生成**（I8） |
| `sedimented_skill_id` | ref? | 毕业后指向环节库 Skill | graduated 时必填 |

策略表保存触发条件、步骤、适用边界和状态。每段 Episode 的应用结果只计入一次。步骤或边界变化时另建版本，避免把旧做法的成功率归给新版本。

**例（完整一生，从归纳到毕业）**

**① 归纳**：四段图书馆目录的 Episode 支撑同一提案。EP1 复用可借状态筛选组件并通过键盘测试，EP3 复用馆藏位置筛选并通过空结果测试，EP4 复制筛选控件后漏掉焦点管理，验收失败，EP5 复用分类筛选并通过移动端测试。系统生成 `policy_promotion` 提案，人工确认（下文示例称 G3）后进入试用期：

> `trigger` 设为「在同一目录内新增筛选」，`procedure` 为「查找同类控件，检查输入与状态契约，验证键盘操作和空结果」，`boundary` 为「仅用于采用相同交互契约的目录页」。

**② 字段语义**：`support: 4` 记录四段支撑提案的 Episode；`success_count: 3 / failure_count: 1` 记录三次通过和一次因焦点管理失败，`reliability = 0.75` 仅描述这四次观察。试用期间在新任务上另计结果，以免把归纳所用样本当成独立验证。审批门和数值阈值都是本例的设计参数。

**③ 试用期的三条出路**：

```text
probationary ──持续成功──▶ stable ──support≥3 且过 G3──▶ graduated（毕业）
                                │                        └ sedimented_skill_id → 环节库 Skill，退出注入
                                └──连续失败 ≥K──▶ demoted（自动降级，退出注入，留档可查）
```

降级示例：设计系统迁移导致类名规则变化，P1 连续 3 次把 Agent 带偏 → `consecutive_failures ≥ K` → 自动 demoted——**经验的淘汰由反馈驱动**，与事实通道"由证据纠正"形成对照。

**④ 与 Episode 的喂养关系**（两者分属两通道、不可合并的原因）：

```text
Episode（4 段，含 reward）──归纳──▶ Policy P1
                                      │
        未来执行"新组件任务" ◀──注入（建议）──┘
                    │
              产生新 Episode（成功/失败）──回流──▶ 更新 P1 的 support / success / failure
```

Policy 的统计信用永远以 **Episode 为分母**——说"这个做法成功率 75%"必须以真实经历计数。

#### 内容实体对比速查（Observation / MentalModel / Episode / Policy）

Claim 是原子层（§3.3），下表对比其上的四个高阶内容实体——两个管认知（事实通道），两个管经验（经验通道）：

| 维度 | **Observation** | **MentalModel** | **Episode** | **Policy** |
|---|---|---|---|---|
| 通道 | 事实通道·中层 | 事实通道·顶层 | 经验通道·载体 | 经验通道·核心 |
| 一句话 | 近期趋势速写 | 长期稳定画像 | 一次完整经历 | 带信用的做法 |
| 数据来源 | ≥2 条 Claim | Observation+Claim（≥3 跨≥2 源） | Task/Run 日志映射 | 多段 Episode 归纳 |
| 谁生成 | Worker 自动 | G3 门人工确认 | 执行结束自动 | G3 门人工确认 |
| 生成门槛 | ≥2 Claim（可同源） | ≥3 跨≥2 源（防单源洗白） | 一次执行即一段 | 多段 + 试用期 |
| 失效方式 | 源撤**一步自动** stale | 源撤**级联** stale→rebuilding | **永不失效**，历史不可改写 | 连败**统计降级** demoted |
| 时间语义 | 时间窗聚合（"近两周"） | 跨时间稳定（"一直是"） | 时间容器（09-12 10:00~11:47） | 无时限，只看统计 |
| 冲突语义 | 可被新观察替代 | 可被重建替代 | 无冲突（并存） | 无冲突（只竞争统计信用） |
| 注入位置 | 按需检索 | **System Prompt 顶层** | 不注入（复盘用） | 按需检索（建议） |
| 去向 | 潮汐式重建 | 稳定演化 | 永久留档 | **graduated → Skill** |

> 一句话记住四者：**Observation 是系统看到你"最近"在干嘛，MentalModel 是系统确认你"一直"是什么样，Episode 是系统存着你"那次"怎么做的，Policy 是系统统计出"这类事"该怎么办**——前两个管认知（随证据修正），后两个管经验（随反馈淘汰）。

### 3.8 Relation 记忆关系 —— 类型化、带时效、带来源的边

> **职责**：连接两个内容实体，表达它们之间的语义关系。关系是一等公民，但**边不复活死记忆**（I6）。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` | ID | — | — |
| `from_id` / `to_id` | ref | 端点（Claim / Observation / MentalModel / Episode / Policy） | 跨聚合 id 引用 |
| `relation_type` | enum | SUPPORTS / CONTRADICTS / ABOUT / SUMMARIZES / FOLLOWS / REPLACED_BY | **封闭枚举** |
| `confidence` | float | 边置信度 | [0,1] |
| `valid_from` / `valid_to` | datetime? | **边自身的有效期**，独立于端点 | — |
| `provenance` | Provenance | deterministic / manual / approved_proposal | **必填**；approved_proposal 边只能由提案审批产生 |
| `proposal_id` | ref→Proposal? | 来源提案 | provenance=approved_proposal 时必填 |

关系类型使用封闭枚举。新增类型时需要一起定义允许的端点、方向和可见性。例如 REPLACED_BY 从旧断言指向新断言，CONTRADICTS 表示两条断言在相同范围和有效期内无法共存。

**实体级约束（关系层三条红线）**：① **边不复活死记忆**——端点不可见（过期/撤回/超时）则边不可见；② 新增 CONTRADICTS 边 → 自动开冲突提案；③ 确定性规则可自动建边（如 supersede 时自动建 REPLACED_BY），**语义边必须走提案**。

> **例**：`{from: C1(少注释), to: M1(简洁主义画像), type: SUPPORTS, confidence: 0.9, provenance: deterministic}`
> `{from: C9("现在觉得适度注释好"), to: C1, type: CONTRADICTS, provenance: deterministic}` → 自动触发冲突提案。

### 3.9 EvidenceLink 证据链

> **职责**：把"被支撑物"和"来源"连起来。`recall` 的每条结果都能一路追溯到当初那句原话——记忆可信的根基（I1/I5 的物理载体）。

| 字段 | 类型 | 说明 | 约束 |
|---|---|---|---|
| `id` | ID | — | — |
| `derived_type` / `derived_id` | ref | 被支撑物（Claim / Observation / MentalModel / Policy） | — |
| `evidence_type` / `evidence_id` | ref | 来源（RawEvent / Claim / Observation / Episode） | — |
| `relation` | enum | supports / derived_from / supersedes | — |

**实体级约束**：① Claim 落库与证据链写入**同一事务**（聚合一致性）；② Observation 的证据必须指向 Claim，MentalModel 的证据必须指向 Observation/Claim——**深度层级不可跳**；③ 模型生成的文字本身不能充当事实来源。

### 3.10 Exposure 投放 & 3.11 Feedback 反馈 —— 闭环的锚点

> **职责**：回答"哪些记忆真的被用过、用得对不对"。反馈不直接改记忆内容，它聚合为 usefulness 影响排序、strength 和保留期。

| Exposure 字段 | 说明 | 约束 |
|---|---|---|
| `id` / `run_id` / `memory_id` | 注入到哪次执行 / 哪条记忆 | — |
| `rank` / `score` / `token_cost` | 排名 / 召回分 / token 占用 | — |
| `injected` | 是否真正进入模型输入边界 | **只在内容真正进入输入边界后置位**；置位失败不撤回文本，只降级反馈归因 |
| `feedback_id` | 反馈锚点 | **每次投递一条，一物一锚**（1:1） |

| Feedback 字段 | 说明 | 约束 |
|---|---|---|
| `exposure_id` | 归因路径 | **必须挂在 Exposure 上，禁止直接挂记忆**——归因必须经过"投递"这一环（I5） |
| `helpful` | -1 / 0 / +1 | — |
| `how_used` | cited / ignored / contradicted | 记忆在输出中的实际使用方式 |
| `task_outcome` | 任务结局评分 | 由评测闭环或用户写入 |

**反馈回流的三个出口**：排序权重↑ / strength↑ / 保留期延长。反馈若暗示记忆有误 → 生成修正提案走 G5 门，**不直接改内容**。

### 3.12 Proposal 提案 —— 治理队列的统一形态

> **职责**：所有需要决策的记忆变更统一排队，机器与人在同一个队列上协作。

八种类型：`claim_promotion`（candidate→active）/ `conflict_resolution` / `dedup_pair` / `mental_model_consolidation` / `relation_proposal` / `policy_promotion` / `skill_promotion` / `task_creation`（前瞻记忆出口）。

| 字段 | 约束 |
|---|---|
| `type` / `payload` | type 封闭枚举；payload 承载候选集（如冲突双方 claim_ids） |
| `status`: open / manual_required / resolved / dismissed | **同一冲突组同时只有一个 open generation** |
| `revision` + `fingerprint` | **并发安全（CAS）**：任一过期则拒绝写入 |
| `terminal_rationale` | **终态理由不可变**——决策要经得起回看 |

**实体级约束**：确定性规则（白名单）可自动 resolve，其余全部人工；**自动决策也必须留审计**。

> **设计说明**：冲突案例（ConflictCase）**不设独立实体**——它的生命周期与提案完全一致，候选集由 payload 承载，独立实体会造成双写。

### 3.13 GovernanceRecord 治理记录 —— 不可变账本

> **职责**：每一次门决策（含自动决策）的 append-only 账本。治理可回溯的物理载体（I7）。

| 字段 | 说明 | 约束 |
|---|---|---|
| `proposal_id` / `action` / `actor` | 关联提案 / 动作 / 决策人（mis 或自动规则名） | — |
| `before_hash` / `after_hash` | 变更前后状态快照哈希 | **append-only，每次变更恰好一条** |
| `compensating_record_id` | 补偿记录（回滚用） | 可逆操作通过补偿实现，**不修改历史** |

---

<h2 id="memory-governance">中篇 · 关系与治理</h2>

## 四、值对象明细

### 4.1 Scope —— 作用域

```text
Scope = "global" | "project:{project_id}"
```

- **为什么是值对象不是实体**：它没有独立生命周期，两个 `global` 是同一个值，相等性由属性定义（现有领域模型中 Scope 也定位为"属性，非独立实体"，此处保持一致）。
- **层级预留**：V1 只有两档。未来扩展 team/persona 层时，Scope schema 预留 `type` 字段，**conflict_key 包含 scope 完整值**——加层不改 key 结构。
- **⚠ 层级 ≠ 授权继承**：项目记忆不能因为归属某组织就默认对组织成员可见。V1 单用户无此问题，预留此原则防止未来踩坑。

### 4.2 Coordinates —— 执行坐标

```text
Coordinates = { session_id?, task_id?, run_id?, agent_id? }  // 至少一项非空
```

RawEvent 与 Episode 通过坐标与执行域（Task/Run/观测日志四层）对接，**复用坐标、独立实体**——Episode 是记忆域对执行经历的视角，Task/Run 是执行域实体，职责不同不合并。

**与[可观测性](../observability/)的接缝——Log-then-Extract**：先记录执行事件，再由异步消费者从 Session、Trace、Turn、Step 中抽取记忆证据。消息对应可引用的输入或输出，工具请求与结果通过调用标识配对，任务结束事件提供终态。用户显式保存的记忆和独立评测报告可直接进入证据入口。抽取消费者用原始事件标识去重，避免重放时重复计入同一次经历。① **保证投递可追溯**：上下文快照和记忆曝光记录共享同一投递标识；如果分库写入，可用事务性发件箱保证失败后能补写，评测以已确认的投递记录归因。② **解耦保留期**：RawEvent 保存最小脱敏证据快照，日志归档后仍能说明记忆来源，同时服从撤回和删除策略。执行日志保留完整时序、token 和延迟，Episode 留任务摘要及错误签名，分别服务于执行诊断和经验检索。

### 4.3 Trace —— 轨迹步（Episode 内嵌）

```text
Trace = { seq: int, action: string, observation: string, error_signature?: string, value?: float }
```

- 无独立身份（仅 episode 内 seq 序号）、不可变、靠 (episode_id, seq) 定位——典型值对象。
- `error_signature` 是失败模式聚类的钩子：同类失败跨 Episode 聚合，是 Policy 降级与失败模式分析的原料。

### 4.4 Alias —— 带证明的别名（Entity 内嵌）

```text
Alias = { value: string, evidence_refs: RawEvent[], occurrences: int }
```

别名不是裸字符串——"我""本人""用户"指向 `person:user` 必须有证据。**禁止仅凭名字自动合并实体**。

### 4.5 Slot —— 受控槽位

```text
SlotRegistry（封闭） = {
  preference.*   // 偏好：code_style / language / output_format ...
  architecture.* // 架构：stack / pattern / data_flow ...
  behavior.*     // 行为：approval_habit / work_hours ...
  skill.*        // 技能：擅长/不擅长
  fact.*         // 一般事实
}
```

**槽位 vs 标签的分界**：槽位**封闭**、驱动冲突检测与保留策略（同槽位新值=冲突）；标签**开放**、只影响检索。偏好折叠进 `preference.*` 槽位而非独立实体，正是这条分界的结果。

### 4.6 ConflictKey —— 冲突键

```text
ConflictKey = hash(scope + subject_entity_id + slot + normalize(qualifiers))
```

由 Claim 字段**派生**，落库为列以支撑唯一约束。"同 key 同时至多一个 active"是数据库级不变量（I3），**根本不过 LLM**——可确定的事不允许变成概率的事。

### 4.7 Qualifiers —— 限定词

```text
Qualifiers = { time?: 区间, condition?: string, context?: string }
```

参与冲突键归一化（"在移动端"和"在桌面端"的偏好不冲突——qualifiers 不同则 key 不同，可共存）。"暂时换成浅色模式"的"暂时"就是 qualifier——它让新旧偏好不构成硬冲突，而是带时效的并存。

### 4.8 Provenance —— 来源戳

```text
Provenance = "deterministic" | "manual" | "approved_proposal"
```

Relation 的必填字段。确定性规则建的边无需审批（如 supersede 自动 REPLACED_BY），语义边必须走提案——**边本身也有出身**。

### 4.9 Tombstone —— 删除墓碑

```text
Tombstone = { reason: string, deleted_at: datetime, scope: Scope, deleted_by: string }
```

物理删除前先行落墓碑：遗忘流程 fail-closed（I9）的载体——删除语义模糊（争议中/有下游依赖）时拒绝删除。**墓碑账本还阻止旧备份把已删除的记忆重新带回系统**。

### 4.10 ContextPacket —— 上下文包（瞬态）

```text
ContextPacket = { entries: MemoryEntry[], budget: TokenBudget, echo_excluded: id[] }
```

读路径组装产物，**不落库**（仅 Exposure 落库）。它就是"工作记忆"的物理形态——每次执行动态组装，用完即弃。

### 4.11 ContentHash —— 内容指纹

RawEvent 幂等与精确去重的依据（写路径三层去重的第一层：精确 content_hash → conflict_key → 语义近重复）。

---

## 五、关系全景

### 5.1 ER 总图

```text
                         ┌──────────────┐
                         │   RawEvent   │  不可变证据底座（双通道共享起点）
                         └──────┬───────┘
              ┌─────────────────┴──────────────────┐
              ▼ 事实通道（维护认知）                  ▼ 经验通道（积累经验）
       ┌────────────┐                        ┌────────────┐
       │    Claim   │                        │  Episode   │
       │ （原子断言）│                        │  + Trace[] │
       └─────┬──────┘                        └─────┬──────┘
             │ ≥2 条派生（Worker 自动）               │ 多段归纳（统计信用）
             ▼                                         ▼
       ┌─────────────┐                            ┌────────────┐  毕业（G3 门）
       │ Observation │                            │   Policy   │ ──────────▶ Skill（环节库）
       └──────┬──────┘                            └────────────┘  graduated 退出注入
              │ ≥3 跨≥2 源 + G3 门
              ▼
       ┌─────────────┐
       │ MentalModel │  实体稳定画像（用户画像落点，System Prompt 顶层）
       └─────────────┘

  Entity ◀──subject（主语坐标系）── Claim / Observation / MentalModel / Episode / Policy
  Relation 六型：内容实体间 N:M（SUPPORTS / CONTRADICTS / ABOUT / SUMMARIZES / FOLLOWS / REPLACED_BY）
  EvidenceLink：Claim / Observation / MentalModel / Policy ◀── RawEvent / Claim / Observation / Episode（层级不可跳）
  版本链：Claim ──supersedes──▶ Claim（单链无环，旧值退出当前召回、保留历史审计）
  闭环链：MemoryEntry ──Exposure──▶ Run ──Feedback──▶ usefulness ──回流──▶ 排序 / strength / 保留期
  治理链：Proposal（八型, CAS）──审批──▶ 状态迁移 + GovernanceRecord（append-only 账本）
```

### 5.2 关系一览表

| 关系 | 从 → 到 | 基数 | 承载 | 关键约束 |
|---|---|---|---|---|
| 提炼 | RawEvent → Claim | N:M | EvidenceLink(supports) | 同事务写入（I1） |
| 派生 | Claim → Observation | N:M | EvidenceLink(derived_from) | ≥2 Claim；允许同源 |
| 固化 | Observation/Claim → MentalModel | N:M | EvidenceLink(derived_from) | ≥3 跨≥2 源；G3 门 |
| 支撑 | Episode → Policy | N:M | Policy.support/gain 统计 | 分母是经历次数 |
| 沉淀 | Episode → Claim | 1:N | Episode.linked_claim_ids | 过提炼管道，非直接映射 |
| 毕业 | Policy → Skill | 1:1 | sedimented_skill_id | stable+support≥3；G3 门 |
| 主语 | Entity → 五内容实体 | 1:N | subject_entity_id | subject 守卫 |
| 记忆关系 | 内容实体 ↔ 内容实体 | N:M | Relation | 六型封闭；边不复活死记忆（I6） |
| 替代 | Claim → Claim | 1:1 | supersedes_id + REPLACED_BY 边 | 单链无环；同 key 二选一（I3） |
| 投放 | MemoryEntry → Run | 1:N | Exposure | injected 边界置位 |
| 反馈 | Exposure → Feedback | 1:1 | feedback_id 锚 | 禁止直接挂记忆（I5） |
| 治理 | Proposal → GovernanceRecord | 1:N | action 记录 | approved 必有记录（I7） |
| 别名 | Entity → RawEvent | N:M | Alias.evidence_refs | 同类型内唯一指向 |

---

## 六、约束体系

### 6.1 全局不变量（I1–I12，跨实体红线）

| # | 不变量 | 一句话理由 |
|---|---|---|
| **I1** | **无证据不落库**：任何 active 记忆可沿 EvidenceLink 追溯到 RawEvent | 记忆可信的根基；模型生成的文字不能充当事实来源 |
| **I2** | **反洗白**：source_authority ≤ 最低证据事件的权威度 | 外部信息不能靠 Agent 转述变成"用户说的" |
| **I3** | **单一真相**：同 conflict_key 同时至多一个 active | 防记忆库自相矛盾；数据库级约束，不过 LLM |
| **I4** | **时间双轨**：valid_time 与 recorded_time 独立 | 分别回答"当时什么为真"与"当时系统知道什么"；迟到数据、纠正、审计、历史回放都依赖它 |
| **I5** | **归因链完整**：Feedback → Exposure → Memory → Evidence → RawEvent 全链可查 | 反馈可审计 |
| **I6** | **边不复活死记忆**：端点不可见则边不可见 | 遗忘不可被关系绕过 |
| **I7** | **提案不可绕过**：任何 approved 状态变更必须对应一条 GovernanceRecord | 治理可回溯，含自动决策 |
| **I8** | **量不足不硬提**：Observation ≥2 Claim；MentalModel ≥3 跨≥2 源；Policy ≥ 多段 Episode；Skill ≥ stable+support≥3 | 反幻觉固化 |
| **I9** | **删除 fail-closed**：语义模糊（争议中/有下游依赖）→ 拒绝删除；墓碑阻止旧备份复活 | 不可逆操作宁拒勿错 |
| **I10** | **echo 抑制**：本轮已注入内容不参与下轮召回 | 防上下文自污染 |
| **I11** | **记忆不携带越权指令**：Policy 注入是建议非命令；权限变更暗示 → Proposal 转交对应领域 | 程序记忆 ≠ 系统指令 |
| **I12** | **权限与有效性是硬约束**：读路径先过滤后排序，高分不可越 scope、不可用过期 | 约束不可被相似度高分抵消 |

### 6.2 准入白名单/黑名单（AdmissionPolicy："什么值得记"）

海马体是挑剔的编辑不是录音机——选择性编码发生在写入时，不够格的直接不入库。

**值得**：用户明确表达的稳定偏好 · 持续有效的业务/技术约束 · 可复用的成功或失败经验 · 跨会话需继续的承诺（→ task_creation 提案）。

**不值得**：一次性中间推理 · 无业务价值的寒暄 · 可随时查询的高频变化数据（查权威系统，原则 7）· 未确认的猜测（推断不升级为事实）· 密码/Token 等秘密（准入硬拒绝）· 无信息量的操作噪声。

**来源分级准入**：`origin_class` 参与决定能否形成断言。用户直述可形成 Claim 候选。网页、定时任务和子 Agent 的输出可以保存为 Event，仍需检查原始证据和访问权限。将来源校验放在模型抽取前，并在断言写入时再次校验，避免未经证实的内容升级为长期事实。

> **对话里出现过 ≠ 应该长期记住。**

### 6.3 冲突裁决维度（G2 门，禁止"最新一条赢"）

同 conflict_key 对立值出现时，裁决综合考虑：**来源权威性**（high > medium > low）· **业务有效期**（valid_time 更新的优先）· **适用范围**（qualifiers 是否更贴当前场景）· **明确纠正关系**（用户显式说"之前说错了"权重最高）。涉及权限/审批/合同的冲突 → 强制人工，禁止自动裁决。

---

<h2 id="memory-lifecycle">下篇 · 生命周期与验证</h2>

## 七、记忆生命周期：四环 + 五门

### 7.0 总览

记忆的整洁靠"睡眠"——后台 Worker 扮演认知科学里的睡眠巩固：白天（读写时）快速记录，后台异步完成去重收敛、冲突归并、派生维护、TTL 清理，**不阻塞在线读写**。

```text
        ┌────────── 写路径环（出生）──────────┐
        │ 采集→提炼→准入→归一→去重→冲突→定案   │
        └───────────────┬───────────────────┘
                        ▼
        ┌────────── 读路径环（服务）──────────┐
        │ 意图→召回→过滤→排序→组装→投递       │
        └───────────────┬───────────────────┘
                        ▼
        ┌────────── 反馈环（验证）────────────┐
        │ 投递→使用→收集→聚合 usefulness→回流 │
        └───────────────┬───────────────────┘
                        ▼
        ┌────────── 维护环（衰老与死亡）───────┐
        │ 衰减→过期→归档→派生→固化→毕业→遗忘  │
        └─────────────────────────────────────┘
  人类只在五门出现：G1 提升 G2 冲突 G3 固化 G4 遗忘 G5 修正
```

### 7.1 写路径环（出生）

| 阶段 | 发生什么 | 触碰实体 | 谁决策 |
|---|---|---|---|
| 1 采集 | 事件幂等入库，带坐标与来源戳 | RawEvent | 机器 |
| 2 提炼 | 有界 LLM 原子提取（有 claim 预算上限，防一次对话炸出几十条候选） | 候选 Claim | 机器 |
| 3 准入 | 确定性检查：重要性 / 证据可定位 / 无密钥 / subject 合法 / 白名单黑名单 / **来源分级 enforce**（§6.2） | — | 机器（纯规则） |
| 4 归一 | 实体解析（别名→规范实体）、槽位映射、双时态锚定 | Entity | 机器 |
| 5 去重 | 三层递进：精确 content_hash → conflict_key → 语义近重复 | Claim | 机器 |
| 6 冲突 | 确定性规则白名单内自动消解；灰区 → 提案 | Proposal | **机器 + 人** |
| 7 定案 | 状态迁移 + 证据链 + supersede + 审计，**单事务原子提交** | Claim + GovernanceRecord | 机器 |

行动型 Event（工具调用、操作反馈）另有独立入口：及时组织成 Episode/Trace，**不必等待事实抽取完成**——这是双通道的写入解耦。

### 7.2 读路径环（服务）

| 阶段 | 发生什么 | 约束 |
|---|---|---|
| 1 意图 | current_state / historical / preference / procedure 路由 | **不同意图走不同时间轴**：historical 问"当时什么为真"，current_state 问"现在什么为真" |
| 2 召回 | 词法 + 语义 + 标签 三路候选；高置信实体约束隔离同名对象 | — |
| 3 过滤 | scope + 双时态 + status + sensitivity 可见性 | **I4/I6/I12 在此生效——过滤先于排序** |
| 4 排序 | 相关性 × 新近度 × 重要性 × **usefulness（反馈回流点）** | — |
| 5 组装 | token 预算 + echo 抑制 + 等价组折叠 + 证据附带 | I10 |
| 6 投递 | 生成 ContextPacket，每项一条 Exposure + feedback 锚 | I5 |

以界面主题为例，「现在用什么主题」用当前有效期过滤；「上月当时记录的主题是什么」还需将记录时间限制在上月的查询时点。同一条迟到纠正因此可能影响前者，同时保留后者的历史结果。

**注入分层**：MentalModel（画像）注入 System Prompt 顶层；Claim/Observation/Policy 按需检索注入；Episode 不直接注入（token 灾难），用于复盘与失败模式分析。

### 7.3 反馈环（验证）

```text
投递（Exposure.injected 置位）→ Agent 使用（how_used: cited/ignored/contradicted）
→ 收集 helpful / task_outcome → 聚合 usefulness
→ 回写三处：排序权重↑ / strength↑ / 保留期延长
→ 反馈暗示记忆有误？→ 生成修正提案 → G5 门 → 走写路径，不直接改内容
```

### 7.4 维护环（衰老与死亡，后台 Worker 异步并行）

| 阶段 | 发生什么 |
|---|---|
| 衰减 | strength 按曲线定期 ×0.9（下限 0.1），曝光和使用可续命——遗忘是免疫系统不是故障，为高价值记忆腾出检索带宽 |
| 过期 | volatility 决定 TTL；ephemeral 到期 → expired |
| 归档 | archived 清空向量索引，保留正文（可复活） |
| 派生 | Worker 维护 Observation：源 Claim 聚齐 ≥2 → 自动派生；撤源自动 stale |
| 固化 | Observation/Claim 聚够 3 条跨 2 源 → MentalModel 提案（G3）；Episode 聚够多段 → Policy 提案（G3） |
| 毕业 | Policy stable 且 support≥3 → Skill 提案（G3）→ 沉淀环节库，Policy 转 graduated |
| 演化 | supersede 版本链推进；源失效 → Observation/MentalModel 级联转 stale 重建 |
| 遗忘 | 显式 forget → Tombstone 先行 → 物理删除（fail-closed，G4） |

### 7.5 五个人类门（G1–G5）——治理只在灰区

| 门 | 位置 | 内容 |
|---|---|---|
| **G1 提升门** | Claim: candidate → canary → active | **双通道**：direct_user 显式来源自动进 canary；agent_observed/推断来源必须人工。canary 态只灰度注入部分执行，观察期通过后自动转正 |
| **G2 冲突门** | 冲突/去重灰区 | 确定性规则之外的对立值，人工裁决（新胜/旧胜/共存/双否），按 §6.3 四维度综合 |
| **G3 固化门** | MentalModel / Policy / Skill 转正 | 量够只是必要条件，人确认才固化——画像影响所有后续注入，必须人拍板 |
| **G4 遗忘门** | 物理删除 | 显式确认；有下游依赖时列出影响面（如"依赖它的 Observation/MentalModel 将转 stale"） |
| **G5 修正门** | 反馈驱动的记忆修正 | 修正走提案回写路径，不直接改 |

### 7.6 状态机汇总

```text
Claim:       candidate → canary → active → {superseded | disputed | retracted | expired | archived}
                          ↑ (G1 双通道: direct_user 自动 / 推断人工)
Observation: active ⇄ stale          （Worker 自动生成、自动失效，无门）
MentalModel: active ⇄ stale → rebuilding   （撤源级联失效；重建不足量降级为 Proposal）
Policy:      candidate → probationary → stable → {demoted | graduated}
Episode:     open → {succeeded | failed | aborted}   （终态不可逆，历史不可改写）
Proposal:    open → {manual_required} → {resolved | dismissed}   （终态理由不可变）
Entity:      active → merged
RawEvent:    无状态机（不可变）· 仅 Tombstone 标记
```

---

## 八、一条记忆的一生（双通道端到端串例）

在图书馆目录示例中，失败回执先进入执行日志并形成 Episode。馆员确认的界面偏好单独形成 Claim；几次筛选改造验证后才提出可复用的 Policy。之后每次采用策略都记录其版本、依据和验收结果。

### 8.1 闭环稳态：同一次执行，四内容实体各记什么

上面的串例是"形成期"（记忆从无到有）。系统成熟后，一次普通执行中四实体同时在场、各司其职——以 12 月某次"写新组件"执行为例（此时 M1 画像已重建生效、P1 已 stable）：

```text
执行开始
  ← 注入 M1（画像）："简洁主义工程师……"        ← System Prompt 顶层，来自 MentalModel
  ← 注入 P1（建议）："复用满足交互契约的目录筛选组件" ← 按需检索，来自 Policy
执行中
  47 步动作全部落入 EP7.traces[]                 ← Episode 正在录制
执行结束（成功，reward 0.9）
  提炼出 C30"组件复用优先于新建"                  ← Claim 沉淀，EP7.linked_claim_ids += C30
  P1: support 4→5, success_count 3→4             ← 统计信用回流（反馈环）
三天后
  C30 与既有 C13/C15 聚合 → Worker 派生 O9"组件复用已成默认工作习惯"   ← Observation 更新（维护环）
```

同一次执行为四条路径提供可关联的证据：开始时注入，结束后提炼和反馈，后台任务随后更新派生记录。维护环可以异步运行。

---

## 九、如何记录领域决策

记录每项决策的动机、备选方案、适用条件和验证证据。把证据保留、冲突处理、撤销和访问权限写成可独立验收的规则。

## 十、与会话、执行和治理衔接

让记忆证据可追溯到会话和执行记录。写入时保留来源、时间和访问范围，读取时校验有效期与权限。

## 十一、如何适配已有记忆系统

用同一批场景比较证据追溯、过期处理和纠错能力。只迁移有明确价值、能持续验证和维护的部分。

## 十二、开放问题

如何在召回效果、可解释性、删除请求和成本之间取得平衡，需要用带冲突和撤销的真实任务验证。

## 附：实现验证

从证据留存和可追溯检索开始，逐步验证跨会话复用、冲突修正和删除传播。

