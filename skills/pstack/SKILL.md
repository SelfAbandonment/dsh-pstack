---
name: pstack
description: "移植自 cursor/plugins/pstack 的严谨工程工作流：22 个 playbook 路由、24 条工程原则、评审面板、TDD、unslop、PR 收尾。用于需要高质量、可验证、可并行的编码、重构、排障或评审任务。"
---

# pstack（DeepSeek Harness 适配版）

上游：`cursor/plugins/pstack` v0.15.51（MIT）。原文按上游宿主的 Task/subagent、模型 slug、slash 命令编写；本目录已做 DSH 适配。

**开工前先读 `DSH-ADAPTER.md`**：上游概念到 DSH 工具（subagent / workflow / goal / worktree）的替换表。
**要挑模型时读 `DSH-MODELS.md`**：原文里的 opus / fable / gemini 只是角色占位。

## 用法

1. 先执行 DSH-ADAPTER.md 的“DSH 任务规则”，按工作量选择以下流程的适用步骤；交付前返回该规则逐项验收和清理。
2. 按步骤执行。需要并行或隔离上下文时用 `subagent` / `workflow`，brief 规则见 `DSH-ADAPTER.md`。
3. 写代码前先命名数据形状；跨函数边界先读 `skills/architect/SKILL.md`。
4. 交付前读 `skills/principle-prove-it-works/SKILL.md`，用真实产物验证，不靠「应该能跑」。
5. 回复和文档先过 `skills/unslop/SKILL.md` 与 `skills/technical-writing/SKILL.md`。

## Playbook（`skills/poteto-mode/playbooks/`）

| 文件 | 场景 |
|---|---|
| `skills/poteto-mode/playbooks/authoring-a-skill.md` | authoring a skill |
| `skills/poteto-mode/playbooks/autonomous-run.md` | autonomous run |
| `skills/poteto-mode/playbooks/autopilot-full.md` | autopilot full |
| `skills/poteto-mode/playbooks/autopilot-stack.md` | autopilot stack |
| `skills/poteto-mode/playbooks/babysit.md` | babysit |
| `skills/poteto-mode/playbooks/bug-fix.md` | bug fix |
| `skills/poteto-mode/playbooks/eval.md` | eval |
| `skills/poteto-mode/playbooks/feature.md` | feature |
| `skills/poteto-mode/playbooks/hillclimb.md` | hillclimb |
| `skills/poteto-mode/playbooks/investigation.md` | investigation |
| `skills/poteto-mode/playbooks/multi-phase-plan.md` | multi phase plan |
| `skills/poteto-mode/playbooks/opening-a-pr.md` | opening a pr |
| `skills/poteto-mode/playbooks/pause-safely.md` | pause safely |
| `skills/poteto-mode/playbooks/perf-issue.md` | perf issue |
| `skills/poteto-mode/playbooks/prototype.md` | prototype |
| `skills/poteto-mode/playbooks/refactoring.md` | refactoring |
| `skills/poteto-mode/playbooks/runtime-forensics.md` | runtime forensics |
| `skills/poteto-mode/playbooks/session-pickup.md` | session pickup |
| `skills/poteto-mode/playbooks/shipping.md` | shipping |
| `skills/poteto-mode/playbooks/trace-forensics.md` | trace forensics |
| `skills/poteto-mode/playbooks/visual-parity.md` | visual parity |
| `skills/poteto-mode/playbooks/worktree-cleanup.md` | worktree cleanup |

## 高频技能

`skills/<name>/SKILL.md`：

`tdd` `unslop` `interrogate` `arena` `swarm` `architect` `sharpen` `reframe` `why` `how` `teach` `blast-radius` `benchmark-checklist` `no-comments` `show-me-your-work` `correct` `reflect` `statechart` `typescript-best-practices` `setup-pstack` `deslop` `control-ui` `control-cli`

`deslop` / `control-ui` / `control-cli` 是随包补上的 DSH 控制技能，分别对应上游 `cursor-team-kit` 插件里的同名命令；`/deslop` 等可直接调用。

## 24 条原则

`skills/principle-<kebab>/SKILL.md`，完整索引见 `skills/poteto-mode/SKILL.md` 的 Principles 段。只引用本次真正读过的叶子文件。

## 硬约束

- 每条结论给证据：命令输出、文件行号、真实运行的返回值。
- 不可逆操作（force-push、部署、删数据、对外发消息）先停下来确认；其余自行推进。
- 所有派工按 DSH-ADAPTER.md 的统一模板，首行读取 worker.md。
- 子代理只做被指派的切片，越界改动一律拒绝。
