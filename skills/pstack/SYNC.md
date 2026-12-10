# 上游同步说明

- 上游：`https://github.com/cursor/plugins`，子目录 `pstack/`
- 移植版本：`plugin.json` 里 `version: 0.15.51`
- 移植时间：2026-12-10
- 许可：MIT（见 `LICENSE`）

## 重新拉取

```powershell
$src = "D:\code\pstack-src"
if (Test-Path $src) { Remove-Item -Recurse -Force $src }
git clone --depth 1 --filter=blob:none --sparse https://github.com/cursor/plugins.git $src
git -C $src sparse-checkout set pstack
```

## 重新适配（顺序很重要）

1. 拷贝：`pstack/skills`、`pstack/agents`、`pstack/docs/guide`、`LICENSE` 到本目录。
2. 文本替换（只替换命令 token，**不要**直接替换 `/poteto-mode`，它会破坏 `skills/poteto-mode/` 路径）：
   - `` `/poteto-mode` `` → `the pstack skill`
   - `` `/setup-pstack` `` → `the pstack setup skill`
   - `~/.cursor/rules/pstack-models.mdc` → `DSH-MODELS.md`
   - `subagent_type: "poteto-agent"` → `the pstack subagent brief (agents/poteto-agent.md)`
   - `subagent_type: "comment-sicko"` → `the comment-sicko brief (agents/comment-sicko.md)`
   - `subagent_type: generalPurpose` / `generalPurpose` → `a general-purpose DSH subagent`
   - `Task subagent` → `DSH subagent`；`Task tool` → `subagent tool`
   - `~/.cursor/projects/` → `other workspaces' session stores`
   - `~/.cursor/skills/` → `~/.agents/skills/`；`.cursor/skills/` → `.agents/skills/`
3. 重写 `skills/setup-pstack/SKILL.md`、`agents/poteto-agent.md`、`agents/comment-sicko.md`（见本目录同名文件）。
4. 检查：相对链接必须全部可解析；`~/.cursor` 应为 0；`/poteto-mode` 只应出现在路径里。
5. 更新 `SKILL.md` 里的版本号与 playbook 表。

## 已知不迁移

`automations/`、`assets/`、`docs/harness/`、`plugin.json`、`.cursor-plugin/` 属于上游宿主的安装与展示层，DSH 不需要；`docs/guide` 保留作阅读材料。
