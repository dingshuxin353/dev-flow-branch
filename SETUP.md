# Branch 仓库创建指引

本目录用于生成独立仓库：`dev-workflow-skill-branch`。

## 1) 在 GitHub 创建新仓库

建议仓库名：`dev-workflow-skill-branch`

## 2) 拷贝模板内容

把本目录全部内容复制到新仓库根目录：

- `README.md`
- `CLAUDE.md`
- `skills/`
- `.workflow-branch.env.example`
- `.gitignore`
- `assets/`

## 3) 初始化并推送

```bash
cd dev-workflow-skill-branch
git init
git add .
git commit -m "chore: init branch workflow skill"
git remote add origin <your-branch-repo-url>
git push -u origin main
```

## 4) 验证互斥声明

确认 README 顶部包含：

- 与 Worktree 版仅可二选一
- 不可同项目并存
- 命令相同但底层流转不同
