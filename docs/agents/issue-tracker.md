# Issue tracker: GitHub

工单与规格保存在 https://github.com/zhouhr251010/robot-social-network-DeGroot/issues，使用 `gh` CLI 操作。

## Conventions

所有工单命令显式指定 `--repo zhouhr251010/robot-social-network-DeGroot`。

- 创建：`gh issue create --repo zhouhr251010/robot-social-network-DeGroot --title "..." --body-file <file>`。
- 读取：`gh issue view <number> --repo zhouhr251010/robot-social-network-DeGroot --json number,title,body,labels,comments`。
- 列表：`gh issue list --repo zhouhr251010/robot-social-network-DeGroot --state open --json number,title,body,labels,assignees`，按需加 `--label`。
- 评论：`gh issue comment <number> --repo zhouhr251010/robot-social-network-DeGroot --body-file <file>`。
- 标签：使用 `gh issue edit` 的 `--add-label` / `--remove-label`；角色名称见 `triage-labels.md`。
- 关闭：先评论结论，再运行 `gh issue close <number> --repo zhouhr251010/robot-social-network-DeGroot`。已关闭工单的补充结论仍用独立评论。

首次写入前用 `gh repo view --json nameWithOwner,viewerPermission` 核对目标与权限；始终操作上述项目仓库。

## Pull requests as a triage surface

**PRs as a request surface: no.**

## Skill operations

- “publish to the issue tracker”：创建 GitHub Issue。
- “fetch the relevant ticket”：读取指定 Issue。

## Wayfinding operations

- Map：一个带 `wayfinder:map` 标签的 Issue，正文包含 Notes / Decisions-so-far / Fog。
- Child ticket：通过 GitHub sub-issue 关联 Map，标签为 `wayfinder:research`、`wayfinder:prototype`、`wayfinder:grilling` 或 `wayfinder:task`。若 sub-issue 不可用，Map 使用任务列表，子工单正文写 `Part of #<map>`。
- Blocking：使用 GitHub 原生工单依赖；不可用时在正文顶部写 `Blocked by: #<number>, #<number>`。所有阻塞工单关闭后才可开始。
- Frontier：按 Map 顺序选取开放、未指派且没有开放阻塞项的第一个子工单。
- Claim：开始工作前将工单指派给当前执行者（`gh issue edit <number> --repo zhouhr251010/robot-social-network-DeGroot --add-assignee @me`）。
- Resolve：评论答案、关闭子工单，并在 Map 的 Decisions-so-far 中追加结论摘要与工单链接。
