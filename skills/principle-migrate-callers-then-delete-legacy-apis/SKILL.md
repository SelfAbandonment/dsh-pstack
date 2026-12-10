---
name: principle-migrate-callers-then-delete-legacy-apis
description: "Apply when introducing a new internal API while old callers still exist. Migrate callers and delete the old API in the same wave instead of preserving compatibility layers."
disable-model-invocation: true
---

# principle-migrate-callers-then-delete-legacy-apis

这是 pstack 技能包里的 `principle-migrate-callers-then-delete-legacy-apis`。

执行前先完整读取:
`../pstack\skills\principle-migrate-callers-then-delete-legacy-apis\SKILL.md`

并按其步骤处理本次任务；文中相对引用（playbook、principle、references）以该文件所在目录为基准。

角色模型路由见 `../pstack\DSH-MODELS.md`；Cursor 概念到 DSH 工具的替换见 `../pstack\DSH-ADAPTER.md`。
