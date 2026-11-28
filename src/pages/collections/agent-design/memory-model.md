---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 记忆领域模型"
order: 11
previous: memory
next: sessions
---

# Agent 记忆领域模型

记录层保存可追溯的原始证据，事实层提炼可核对的陈述，归纳层维护可复用的偏好与经验。各层用来源关系连接，支持纠错与追溯。

## 通用示例

例如，两条记录给出了不同的报告截止时间。保存观察时间和有效时间，用替代关系标明旧判断何时失效。

## 验证方法

检查重复写入、冲突证据、历史查询及删除请求。归纳结果应能解释它由哪些证据支持。
