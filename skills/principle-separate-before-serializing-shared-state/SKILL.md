---
name: principle-separate-before-serializing-shared-state
description: "Apply when concurrent actors might write to the same file, branch, key, or state object. Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant."
disable-model-invocation: true
---

# principle-separate-before-serializing-shared-state

这是 pstack 技能包里的 `principle-separate-before-serializing-shared-state`。

执行前先完整读取:
`../pstack\skills\principle-separate-before-serializing-shared-state\SKILL.md`

并按其步骤处理本次任务；文中相对引用（playbook、principle、references）以该文件所在目录为基准。

角色模型路由见 `../pstack\DSH-MODELS.md`；Cursor 概念到 DSH 工具的替换见 `../pstack\DSH-ADAPTER.md`。
