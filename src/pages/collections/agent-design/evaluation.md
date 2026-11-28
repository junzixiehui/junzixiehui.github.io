---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 评测"
order: 9
previous: testability
next: memory
---

# Agent 评测

从用户任务出发定义成功标准，将可机械验证的条件（文件存在、字段完整、引用可解析）和需要人工判断的指标（相关性、清晰度）分别评价。

## 通用示例

例如，会议行动项提取可以检查负责人、事项和截止时间是否正确，以及不确定项是否注明待确认。

## 验证方法

用同一批基准对比变更前后表现，保留失败样例和原始证据。固定输入和评价口径，防止评分变化来自评测集漂移。
