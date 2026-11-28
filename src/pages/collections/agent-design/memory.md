---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 记忆与跨会话经验"
order: 10
previous: evaluation
next: memory-model
---

# Agent 记忆与跨会话经验

只沉淀未来可能复用的事实、经验和偏好，并记录来源、生效时间与适用范围。把写入、提炼、检索和过期治理视为连续的生命周期。

## 通用示例

例如，用户确认常用周报格式后，可以将它作为项目级偏好。下次生成周报时查回该偏好，遇到新的明确要求时保存新版本。

## 验证方法

检查相关命中、错误召回、过期条目和可撤回性。用对照任务判断记忆是否改善了真实结果。
