---
name: planner
description: 产品规划 Skill，负责规划产品方向、版本路线图和迭代排期。当用户提到"产品规划"、"版本排期"、"迭代计划"、"@planner"、"规划"、"roadmap"时使用此 skill。适用于 Dev Workflow 的 Branch 版。
---

# 产品规划 Skill（Branch 版）

负责规划产品方向、版本路线图和迭代排期。

## 路径约定

- 工作区根目录：`<project-root>`
- 文档输出目录：`<project-root>/docs/`
- 状态文件：`<project-root>/.workflow-status.json`

## 工作流程

1. 了解产品背景和目标用户
2. 输出 `docs/roadmap.md`
3. 输出 `docs/sprint-plan.md`
4. 提示调用 `@pm` 进入需求设计

## 优先级建议

- P0：必须做
- P1：应该做
- P2：可以做
- P3：待定
