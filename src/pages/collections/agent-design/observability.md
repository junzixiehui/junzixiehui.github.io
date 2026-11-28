---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 日志模型与可观测性"
order: 6
previous: planning
next: trace-example
---

# Agent 日志模型与可观测性

日志要支持从最终结果追溯到具体决定。可按会话、任务执行、模型轮次和步骤分层，记录工具请求与回执、状态变更、时间和资源消耗。

## 通用示例

例如，用户质疑报告中的结论时，可以从报告回到生成步骤，定位当时使用的文档版本和核验结果。

## 验证方法

用稳定标识串起父子事件，限制日志中的敏感字段。检查超时、异常结束和分支执行时是否仍能还原关键经过。
