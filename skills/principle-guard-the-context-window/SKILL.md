---
name: principle-guard-the-context-window
description: "Apply when context is filling up: large outputs, long files, repeated reads, fan-out planning. Route bulk to subagents; keep summaries in the main thread, not raw payloads."
disable-model-invocation: true
---

# principle-guard-the-context-window

这是 pstack 技能包里的 `principle-guard-the-context-window`。

执行前先完整读取:
`../pstack\skills\principle-guard-the-context-window\SKILL.md`

并按其步骤处理本次任务；文中相对引用（playbook、principle、references）以该文件所在目录为基准。

角色模型路由见 `../pstack\DSH-MODELS.md`；Cursor 概念到 DSH 工具的替换见 `../pstack\DSH-ADAPTER.md`。
