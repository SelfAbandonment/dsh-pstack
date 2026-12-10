---
name: pstack-doctor
description: Verify the dsh-pstack bundle is mounted and complete. Reads the bundle manifest and reports version, playbook count, principle count, and adapter presence.
---

# pstack doctor

You are checking the dsh-pstack installation, not the user's project.

1. Resolve the bundle directory: this skill's `SKILL.md` sits at `<bundle>/skills/pstack-doctor/SKILL.md`, so the bundle root is two levels up.
2. Read `<bundle>/package.json` and report `name`, `version`, `license`.
3. Count `skills/pstack/skills/poteto-mode/playbooks/*.md` and `skills/pstack/skills/principle-*/SKILL.md`.
4. Check that `skills/pstack/DSH-ADAPTER.md` and `skills/pstack/DSH-MODELS.md` exist.
5. Report one table: check, expected, observed, pass or fail. Fail loudly if any expected file is missing.

Do not modify anything.
