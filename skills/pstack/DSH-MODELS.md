# pstack 角色 → DSH 模型

`setup-pstack` 重写这个文件；没有配置的角色继承父会话。

```
# defaults: 1
# budget: large (high)
# note: 当前只探测到一个 provider；面板角色重复同一路线保持扇出，模型多样性不可用
feature, refactoring: deepseek-account/deepseek-flash @ high
bug-fix: deepseek-account/deepseek-flash @ high
perf-issue: deepseek-account/deepseek-flash @ high
hillclimb: deepseek-account/deepseek-flash @ high
judgment and prose: deepseek-account/deepseek-flash @ high
swarm workers: deepseek-account/deepseek-flash @ high
arena runners: deepseek-account/deepseek-flash @ high, inherit-parent, inherit-parent
arena cross-judge pool: deepseek-account/deepseek-flash @ high
interrogate reviewers: deepseek-account/deepseek-flash @ high, inherit-parent, inherit-parent
architect runners: deepseek-account/deepseek-flash @ high
why investigators: deepseek-account/deepseek-flash @ high
reflect tooling: deepseek-account/deepseek-flash @ high
```

## 解读

- `provider/model @ effort`：传给 `subagent` 的 `provider`、`model`、`reasoning_effort`。
- `inherit-parent`：省略 `provider`/`model`，跟随父会话。
- 面板角色是列表：每个条目对应一个并行 subagent，长度决定扇出。
- 换了模型或 provider 后重跑 `skills/setup-pstack/SKILL.md`。
