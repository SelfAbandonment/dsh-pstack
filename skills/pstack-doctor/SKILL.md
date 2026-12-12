---
name: pstack-doctor
description: Verify the dsh-pstack bundle is mounted and complete. Reads the bundle manifest and reports version, playbook count, principle count, adapter presence and read-only runtime capability checks.
---

# pstack doctor

You are checking the dsh-pstack installation, not the user's project.

1. Resolve the bundle directory: this skill's `SKILL.md` sits at `<bundle>/skills/pstack-doctor/SKILL.md`, so the bundle root is two levels up.
2. Read `<bundle>/package.json` and report `name`, `version`, `license`.
3. Count `skills/pstack/skills/poteto-mode/playbooks/*.md` and `skills/pstack/skills/principle-*/SKILL.md`.
4. Check that `skills/pstack/DSH-ADAPTER.md` and `skills/pstack/DSH-MODELS.md` exist.
5. Expect 22 playbooks, 24 principles and 65 top-level skill entries. Check the preset patch, worker.md, and that each playbook linked from pstack/SKILL.md exists. Report missing files and count mismatches separately.
6. Inspect the current DSH tool list, configured routes versus list_subagent_models if available, and read-only executable discovery for Git, Node, browser automation (Playwright and browser binary), Bun, Java/TLC and Lean. Check routine creation and secure secret handoff separately. Do not install, launch browsers, spawn workers, access credentials or modify files.
7. Report bundle integrity separately from optional capabilities. For each capability show observed evidence, affected skill and available / missing / unknown. A path or tool listing means detected, not end-to-end verified. If inspection is blocked say unknown. Missing optional tools do not invalidate the bundle.

Do not modify anything.
