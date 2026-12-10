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

## Install

As a DSH bundle:

```powershell
# local checkout
plugin_manager install_bundle target=D:\code\dsh-pstack

# or straight from git, once the repository is reachable
dsh plugin --profile desktop add github:<owner>/dsh-pstack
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
- **Release tarball (works now)**
  ```powershell
  pnpm add https://github.com/SelfAbandonment/dsh-pstack/releases/download/v0.1.0/selfabandonment-dsh-pstack-0.1.0.tgz
  # or point DSH at it:
  dsh plugin --profile desktop add https://github.com/SelfAbandonment/dsh-pstack/releases/download/v0.1.0/selfabandonment-dsh-pstack-0.1.0.tgz
  ```
- **Plugin index (Discover)**
  Add this URL in DSH Discover or Settings > Plugin market:
  `https://raw.githubusercontent.com/SelfAbandonment/dsh-pstack/master/index.json`
  The index is validated with `@deepseek-ai/dsh-plugin-market-index` before every push.
- **npm** (after a release is published): `dsh plugin add @selfabandonment/dsh-pstack`

## Publishing

The `Publish` workflow attaches a tarball to each GitHub release and publishes
to npm when an `NPM_TOKEN` repository secret is configured with publish rights
on the scope. Without the secret, it skips npm publishing; an invalid token
still causes the publish step to fail.
