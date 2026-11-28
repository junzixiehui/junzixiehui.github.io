---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 工具"
order: 2
previous: context
next: permissions
---

# Agent 工具

工具契约应说清输入、输出、失败原因和副作用。为模型给出便于判断的使用说明，执行层独立校验参数与权限。按任务选择少量能力，降低候选工具之间的歧义。

## 通用示例

例如，议题整理 Agent 可调用资料搜索与提纲生成。搜索返回文档标识、段落和时间，遗漏字段有明确反馈，便于模型继续补齐。

## 验证方法

测试正常、超时、分页、重复请求和参数无效等场景。能改变外部状态的操作应支持结果查询或幂等键。
