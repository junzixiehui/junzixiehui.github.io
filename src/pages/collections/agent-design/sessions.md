---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 会话与状态"
order: 12
previous: memory-model
next: collaboration
---

# Agent 会话与状态

会话保存多轮任务所需的信息，可包括消息、任务版本、环境引用、待处理动作与执行轨迹。用稳定标识连接执行，并为恢复定义准确的边界。

## 通用示例

例如，用户周一发起审阅，周二补交附件。系统从已确认的资料和未完成步骤恢复，并校验源文档有没有变化。

## 验证方法

测试暂停、继续、分叉和并发更新。回放状态时避免把已完成的外部操作再次执行。
