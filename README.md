# dsh-pstack

pstack for DeepSeek Harness. A playbook-routed engineering workflow: reproduce
before fixing, name the data shape, delegate with briefs, verify against the real
artifact, and keep prose clean.

Ported from `cursor/plugins/pstack` 0.15.51 (MIT) and adapted to DSH tools.
See `NOTICE` for the exact changes and `LICENSE` for terms.

## What you get

- 22 playbooks (bug fix, feature, refactor, perf, forensics, shipping, autopilot,
  session pickup, worktree cleanup, and more)
- 24 principles, each a leaf `SKILL.md`
- review panels: arena, swarm, interrogate
- control skills: `deslop`, `control-ui`, `control-cli`
- `pstack-doctor` to verify an installation
- `DSH-ADAPTER.md` mapping every upstream tool name to a DSH tool
- `DSH-MODELS.md` role-to-route table used by subagents

## v0.2.3 · 日常使用

沿用 65 个技能、22 套流程、24 条原则和 Poteto 预设。无需学习新命令。[查看更新日志](CHANGELOG.md)

在 DSH 中安装指定版本（使用其他配置时，把 `desktop` 换成你的配置名）：

```powershell
dsh plugin --profile desktop add https://github.com/SelfAbandonment/dsh-pstack/releases/download/v0.2.3/selfabandonment-dsh-pstack-0.2.3.tgz
```

安装后在新会话中运行 `/pstack-doctor`，确认版本为 `0.2.3`。选中 Poteto 后可以直接描述需求；只想用一次时，试试：

```text
/poteto-mode 修复订单导出漏行。用同一批订单核对行数，保留正式测试，清掉这次的一次性脚本。
```

- 小改直接做；跨模块任务分步验收。改动前确认范围，反复失败先换思路。只有确实能分开做的工作才自动派人。
- 有临时文件时按任务登记。暂停或续做时核对记录；未确认归属的文件保留。异常退出后需恢复原任务，没有常驻后台清理服务。
- 先看已有项目经验，新规则经同意再保存。结果用日常语言说明，没验证的地方单独列出。
- 现有 `/pstack-doctor` 同时报告运行工具是否可见。详细规则见 [DSH 适配说明](skills/pstack/DSH-ADAPTER.md) 和 [临时文件交接](skills/pstack/skills/poteto-mode/worker.md)。

## Install

As a DSH bundle:

```powershell
# local checkout
plugin_manager install_bundle target=D:\code\dsh-pstack

# or straight from git, once the repository is reachable
dsh plugin --profile desktop add github:SelfAbandonment/dsh-pstack
```

The bundle mounts `@deepseek-ai/dsh-skill-filesystem` with a provider rooted at
this package's `skills/` directory, so every skill and `/name` command appears
without copying files into `~/.agents/skills`.

Verify with the `pstack-doctor` skill. It reports the manifest version, playbook
and principle counts, and whether the adapter files are present.

## Use

- New session with the Poteto preset, or
- send `/poteto-mode <task>` for one turn, or
- call a single skill: `/tdd`, `/unslop`, `/interrogate`, `/deslop`,
  `/control-ui`, `/control-cli`, `/pstack-doctor`.

## Layout

```
skills/pstack/          bundle: playbooks, principles, skills, docs, adapter
skills/<name>/          one thin command wrapper per skill
skills/pstack-doctor/   installation check
cordis.patch.yml        two rows: the skill provider and the Poteto preset
```

The bundle also declares the Poteto agent preset: the standard tool set plus a
persona that loads `pstack` at the start of every session. Install once and both
the commands and the persistent mode are available.

## License

PolyForm Noncommercial 1.0.0. Commercial use is not permitted. The upstream MIT
notice is preserved in `LICENSE-UPSTREAM-MIT` and must travel with copies.

## Channels

- **GitHub (works now)**
  ```powershell
  dsh plugin --profile desktop add github:SelfAbandonment/dsh-pstack
  ```
- **Release tarball (v0.2.3)**
  ```powershell
  pnpm add https://github.com/SelfAbandonment/dsh-pstack/releases/download/v0.2.3/selfabandonment-dsh-pstack-0.2.3.tgz
  # or point DSH at it:
  dsh plugin --profile desktop add https://github.com/SelfAbandonment/dsh-pstack/releases/download/v0.2.3/selfabandonment-dsh-pstack-0.2.3.tgz
  ```
- **Plugin index (Discover)**
  Add this URL in DSH Discover or Settings > Plugin market:
  `https://raw.githubusercontent.com/SelfAbandonment/dsh-pstack/master/index.json`
- **npm** (if published to the registry): `dsh plugin add @selfabandonment/dsh-pstack`

## Publishing

The `Publish` workflow attaches a tarball to each GitHub release and publishes
to npm when an `NPM_TOKEN` repository secret is configured with publish rights
on the scope. Without the secret, it skips npm publishing; an invalid token
still causes the publish step to fail.
