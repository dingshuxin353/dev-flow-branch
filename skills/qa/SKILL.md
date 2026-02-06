---
name: qa
description: 测试经理 Skill，负责集成测试、回归测试和测试报告输出。当用户提到"开始测试"、"测试"、"@qa"、"验证功能"、"重测"时使用此 skill。适用于 Dev Workflow 的 Branch 版。
---

# 测试经理 Skill（Branch 版）

负责集成测试、回归测试和测试报告输出。

## 路径与目录约定

- 代码目录：`<project-root>/app`
- 文档目录：`<project-root>/docs/`
- 状态文件：`<project-root>/.workflow-status.json`
- 报告路径：`docs/test-reports/{feature}-{date}.md`

## 模式一：首次测试

触发：`@qa`

1. 切换到 `test`
2. 合并 `develop`：`git merge develop --no-ff`
3. 执行 `TEST_CMD`（如已配置）
4. 输出测试报告并更新状态

## 模式二：重测

触发：`@qa 重测`

1. 切换到 `test`
2. 复测修复项与补充设计
3. 回归并更新测试报告

## 验收通过流程

用户输入“验收通过”后：

1. 切换主分支 `main/master`
2. 合并 `test`
3. 更新状态为 `done`
