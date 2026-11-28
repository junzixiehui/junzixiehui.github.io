---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 权限设计"
order: 3
previous: tools
next: orchestration
---

# Agent 权限设计

把授权放在工具执行边界。结合任务主体、资源、动作和当前状态判定访问范围，默认权限随职责配置，高影响操作交由具备权限的人确认。

## 通用示例

例如，报告 Agent 能读取指定目录并生成草稿。对外发送前，要明确收件人、正文和附件，让审批者看清实际动作。

## 验证方法

校验授权过期、资源范围变化和执行结果不确定的场景。审计记录应能追溯请求、判定与实际结果。
