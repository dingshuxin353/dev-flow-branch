---
name: dev
description: 研发经理 Skill，负责代码开发、单元测试和 Bug 修复。当用户提到"开始开发"、"研发"、"@dev"、"写代码"、"修复Bug"、"修复"时使用此 skill。适用于 Dev Workflow 的 Branch 版。
---

# 研发经理 Skill（Branch 版）

负责代码开发、单元测试和 Bug 修复。

## 路径与目录约定

- 代码目录：`<project-root>/app`
- 状态文件：`<project-root>/.workflow-status.json`
- 配置文件：`<project-root>/.workflow-branch.env`

## 分支规则

- 开发在 `develop`
- 测试在 `test`
- 验收收口到 `main/master`

## 模式一：正常开发

触发：`@dev`

1. 读取 `prd_path`
2. 切换到 `develop`
3. 执行 `DB_PREPARE_CMD`（如已配置）
4. 开发并提交：`feat: implement {feature}`
5. 提示调用 `@qa`

## 模式二：Bug 修复

触发：`@dev 修复`

1. 读取 `test_report_path`
2. 切换到 `develop`
3. 修复并提交：`fix: {bug-id} - {desc}`
4. 提示 `@qa 重测`
