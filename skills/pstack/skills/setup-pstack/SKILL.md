---
name: setup-pstack
description: Configure which DSH models pstack uses per role and at what reasoning budget. Detects the models this session can spawn and writes DSH-MODELS.md.
---

# Setup pstack (DSH)

Write `DSH-MODELS.md` in the pstack skill directory. It overrides the role defaults when a pstack skill spawns a subagent.

## Steps

### 1. Detect available models

Call `list_subagent_models` with no arguments to list providers, then call it with a provider to list that provider's models and reasoning efforts. Never write a provider/model pair you have not seen in that output. `inherit-parent` is always valid: it means the subagent omits `provider`/`model` and inherits this session's route.

### 2. Ask for a budget

Use `ask_user_question` with three options: `large`, `medium`, `small`. `large` keeps each role's default effort, `medium` lowers it one step, `small` lowers it two, on the ladder `max > high > low > off`. No role runs above the highest effort the detected model offers.

### 3. Build the role table

Roles are the labels the skills use: `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, `judgment and prose`, `swarm workers`, `arena runners`, `arena cross-judge pool`, `interrogate reviewers`, `architect runners`, `why investigators`, `reflect tooling`.

For each role, pick a detected route at the target effort. When only one model is available, every role uses it; panel roles keep their fan-out by repeating the route, and the file notes that model diversity is unavailable. `inherit-parent` is a valid value for any role.

### 4. Write the file

Overwrite `DSH-MODELS.md` whole, so reruns are idempotent. Shape:

```
# defaults: 1
# budget: large (high)
# note: one provider available; panel entries repeat the same route
feature, refactoring: deepseek-account/deepseek-flash @ high
bug-fix: deepseek-account/deepseek-flash @ high
judgment and prose: deepseek-account/deepseek-flash @ high
swarm workers: deepseek-account/deepseek-flash @ high
arena runners: deepseek-account/deepseek-flash @ high, inherit-parent, inherit-parent
arena cross-judge pool: deepseek-account/deepseek-flash @ high
interrogate reviewers: deepseek-account/deepseek-flash @ high, inherit-parent, inherit-parent
```

### 5. Confirm

Show the table and the budget, and say which roles fell back to `inherit-parent`. Then tell the user to rerun this skill after they add models or change providers.
