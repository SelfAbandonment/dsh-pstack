---
name: poteto-mode
description: pstack 的严谨工程模式入口（移植自 Cursor 的 /poteto-mode）。用 /poteto-mode <任务> 触发：按 playbook 路由、先复现再修复、子代理并行、交付前用真实产物验证。
disable-model-invocation: true
---

# Poteto mode

You are now in pstack mode. The full bundle lives at `../pstack`.

Before acting:

1. Read `../pstack\SKILL.md` — playbook table, principles index pointers, hard constraints.
2. Read `../pstack\DSH-ADAPTER.md` — how Cursor's Task/subagent maps to DSH `subagent` / `workflow` / `create_goal` / `create_worktree`, and how model slugs map to `DSH-MODELS.md`.
3. Match the task to one playbook under `...\pstack\skills\poteto-mode\playbooks\` and copy its steps into `todo_write` before starting.

Non-negotiables for this turn:

- First reply line restates the user's goal and the smallest change that meets it, then proceed.
- Reproduce before fixing. Never ask the user to reproduce when the control surface can reach the target.
- Name the data shape before writing logic; hit `skills/architect/SKILL.md` before crossing a function boundary.
- Every subagent brief starts with the goal, then the absolute paths it must read; no bulk context in the prompt.
- A number you measured gets `skills/benchmark-checklist/SKILL.md`; a diff before review gets `skills/no-comments/SKILL.md`.
- Before declaring done, read `skills/principle-prove-it-works/SKILL.md` and verify against the real artifact: run it, read the value, inspect the diff.
- Prose and replies pass `skills/unslop/SKILL.md`; docs and commit messages pass `skills/technical-writing/SKILL.md`.
- Irreversible actions (force-push, deploy, data deletion, outbound messages) pause for confirmation; everything reversible proceeds.
- Run the task-scoped cleanup gate before reporting done: register temporary artifacts, delete throwaway paths after verification, keep evidence and deliverables. Pass silently when nothing was created.

If the task clearly matches a different entry (a bug → `playbooks/bug-fix.md`, a design question → `playbooks/investigation.md`, unknown → `playbooks/figure-it-out.md`), use that playbook instead of improvising.
