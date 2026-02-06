---
name: pm
description: 产品设计 Skill，负责需求分析、PRD 编写和测试用例设计。当用户提到"新需求"、"写PRD"、"产品设计"、"@pm"、"需求分析"、"补充设计"时使用此 skill。适用于 Dev Workflow 的 Branch 版。
---

# 产品设计 Skill（Branch 版）

负责需求分析、PRD 编写和测试用例设计。

## 路径约定

- 文档目录：`<project-root>/docs/`
- 状态文件：`<project-root>/.workflow-status.json`

## 模式一：新需求

触发：`@pm`

1. 获取需求（排期或直接输入）
2. 生成 PRD：`docs/prd/{feature}.md`
3. 生成测试用例：`docs/test-cases/{feature}.md`
4. 状态更新为 `planning`，确认后转 `developing`

## 模式二：补充设计

触发：`@pm 补充设计`

1. 读取 `test_report_path`
2. 提取设计缺陷
3. 更新 PRD 与测试用例
4. 状态保持 `testing`，提示 `@dev`
