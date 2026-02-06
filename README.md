# Dev Workflow Skill (Branch 版)

> 面向不熟悉开发流程的团队：你提需求，AI 按规划、设计、开发、测试的完整流程推进，最后你只需验收成品。

## ⚠️ 版本互斥说明（必读）

本仓库是 **Branch 版本**。它与 Worktree 版本在命令层面相同（`@planner` / `@pm` / `@dev` / `@qa`），但底层 Git 工作方式不同。

- 两个版本在同一个项目中 **只能二选一**
- 不要同时安装两套 Skill
- 如果你需要并行隔离代码副本，请改用 Worktree 仓库

## 这个版本适合谁

- 你不想使用 worktree
- 你希望项目目录更轻量（单代码目录）
- 你项目有数据库环境，不想维护多份开发/测试副本

## 核心能力

- **四角色协作**：Planner（规划）、PM（设计）、Dev（研发）、QA（测试）
- **单目录分支流转**：同一代码目录下切换 `develop/test/main`
- **状态闭环**：`planning → developing → testing → reviewing → done`
- **缺陷分流**：代码问题走 `@dev 修复`，设计问题走 `@pm 补充设计`
- **验收收口**：验收通过后合并到主分支并更新状态

## 工作区标准结构（避免歧义）

> 重点：`CLAUDE.md`、`.claude/`、`docs/` 是工作区资产，不进代码仓库。

```text
<project-root>/
├── CLAUDE.md                 # 工作区规则（不进 git）
├── .claude/                  # 本地 skill 安装目录（不进 git）
│   └── skills/
├── docs/                     # PRD/用例/测试报告（不进 git）
├── .workflow-status.json     # 流程状态（不进 git）
└── app/                      # 单代码仓库（main/develop/test 切分支）
```

## Git 分支结构

```text
main/master  - 生产分支，仅接受来自 test 的合并
develop      - 开发分支，日常开发
test         - 测试分支，接受来自 develop 的合并
```

## 工作流程图

![Dev Workflow 流程图](assets/dev-workflow.png)

## 安装

### 1) 安装 skill

```bash
# 在你的工作区中（非代码仓库内）
mkdir -p .claude/skills
cp -r /path/to/dev-flow-branch/skills/* .claude/skills/
```

### 2) 放置规则文件

```bash
cp /path/to/dev-flow-branch/CLAUDE.md <project-root>/CLAUDE.md
```

### 3) 初始化流程目录

```bash
cd <project-root>
mkdir -p docs/prd docs/test-cases docs/test-reports
```

### 4) 初始化代码仓库分支（单目录）

```bash
cd <project-root>/app
DEFAULT_BRANCH=$(git branch --show-current)
git branch develop $DEFAULT_BRANCH 2>/dev/null || true
git branch test $DEFAULT_BRANCH 2>/dev/null || true
```

## 数据库轻量策略（单环境复用）

这个版本默认同一套本地数据库在不同分支复用，不要求每个分支一套 DB。

在 `<project-root>` 创建 `.workflow-branch.env`（可从仓库示例复制）并配置：

- `DB_PREPARE_CMD`：切分支后准备数据库（迁移）
- `DB_RESET_CMD`：需要时重置数据库
- `DB_SEED_CMD`：初始化种子数据
- `TEST_CMD`：测试命令

示例模板见：`.workflow-branch.env.example`

## 使用流程

```bash
# 1. 规划与排期
@planner

# 2. 需求设计与测试用例
@pm

# 3. 开发实现（develop）
@dev

# 4. 测试与报告（test）
@qa

# 5. 验收通过（main/master）
验收通过
```

## 状态机

状态保存在 `<project-root>/.workflow-status.json`：

```text
planning → developing → testing → reviewing → done
               ↑            │
               └── fixing ──┘
                     │
               ↑     │
               └─────┘ (设计缺陷补充)
```

## 产物说明

所有文档都落在 `<project-root>/docs/`（不进代码仓库）：

- `docs/roadmap.md`
- `docs/sprint-plan.md`
- `docs/prd/*.md`
- `docs/test-cases/*.md`
- `docs/test-reports/*.md`

## FAQ

### Q1: 和 Worktree 版能一起用吗？

A: 不能。同一项目仅可二选一。

### Q2: Branch 版的核心优势是什么？

A: 目录轻量、环境成本低，尤其适合数据库较重的项目。

### Q3: 从 Worktree 迁到 Branch 需要做什么？

A: 保留 `docs/` 与状态文件，移除旧 skill，安装 branch skill，然后按本 README 重新初始化分支。

## License

MIT
