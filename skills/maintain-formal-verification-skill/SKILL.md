---
name: maintain-formal-verification-skill
description: "Bring a project's formal verification back in line with the code after the code changes: find the commits that touched verified code, update the model, harness, or properties to describe the code as it is now, rerun, and say whether each failure is drift in the verification or a bug in the code. ..."
disable-model-invocation: true
---

# maintain-formal-verification-skill

这是 pstack 技能包里的 `maintain-formal-verification-skill`。

执行前先完整读取:
`../pstack\skills\maintain-formal-verification-skill\SKILL.md`

并按其步骤处理本次任务；文中相对引用（playbook、principle、references）以该文件所在目录为基准。

角色模型路由见 `../pstack\DSH-MODELS.md`；Cursor 概念到 DSH 工具的替换见 `../pstack\DSH-ADAPTER.md`。
