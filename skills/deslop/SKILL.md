---
name: deslop
description: "Remove AI slop from a code diff: narration comments, dead code, compatibility shims, speculative abstraction. Use before commit or when a diff feels padded."
disable-model-invocation: true
---

# deslop

Remove slop from the current diff without changing behavior. Less code, same result.

## Procedure

1. Fix the scope. Run `git diff` (or list the files you were given) and record it. Refuse to widen it silently.
2. Inventory candidates:
   - narration comments ("now we", "added for", "this handles"), banners, commented-out code
   - dead code: unused helpers, unreachable branches, single-state feature flags
   - compatibility shims for callers that no longer exist
   - speculative abstraction: one-caller wrappers, config for one value, interface with one implementation
   - validation that a boundary already guarantees
3. Keep, and say why: license headers, public API contract docs, comments naming an external constraint the code cannot express, and suppressions that protect a real bug after checking the rule.
4. Delete in one pass. Do not rewrite behavior, rename symbols, or restructure modules.
5. Verify: run the repo's tests, lint, and typecheck, plus the closest runtime check. Record the command and the result.
6. Report a table: removed item, kind, why it was safe, and each keep with its exception.

## Never

Delete tests, weaken assertions, remove a real boundary guard, or edit generated files.
