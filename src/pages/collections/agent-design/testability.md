---
layout: ../../../layouts/Book.astro
collection: agent-design
title: "Agent 可测试性"
order: 8
previous: trace-example
next: evaluation
---

# Agent 可测试性

将外部工具、时钟和模型响应作为可替换依赖，测试状态流转、参数校验与权限等确定性逻辑。用可回放的任务样例检查环境与模型交互。

## 通用示例

例如，模拟工具先超时、随后返回结果，验证重试上限、等待状态及回执记录。检查同一个事件重复送达时是否只处理一次。

## 验证方法

把组件测试、流程回放与真实模型评测组合起来。优化任何一层时保留最能反映用户结果的用例。
