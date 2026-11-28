---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 编排"
order: 4
previous: permissions
next: planning
---

# Agent 编排

把稳定顺序、等待条件和验收标准写入工作流，把需要依据证据判断的步骤交给 Agent。每一步定义输入、输出、失败处理和继续条件。

## 通用示例

例如，内容审阅工作流先收集材料，再检查引用，最后汇总问题。附件缺失时记录等待原因，补齐后从受影响的步骤恢复。

## 验证方法

验证分支、人工等待、重试和部分完成。将步骤状态持久化，让系统重启后可以继续处理。
