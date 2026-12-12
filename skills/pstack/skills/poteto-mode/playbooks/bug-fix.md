### Bug fix

**You own this task. Plan, review, verify.** Investigate locally unless the adapter identifies independent work.

Be scientific. Every shipped line traces to runtime evidence. Belt-and-suspenders that "might help" is a hypothesis, not a fix. It does not ship. When evidence refutes a hypothesis, revert what it motivated. The smallest change the evidence justifies ships, nothing more.

1. Reproduce it yourself on the matching surface via the control skill (Non-negotiables), even when a debug or instrumentation protocol says to ask the user to reproduce. Ask the user only with a stated, specific reason the control surface cannot reach the target, and only after driving it as far as it goes. If it won't reproduce directly, synthesize the trigger, tighten conditions, or instrument until it fires.
2. Record each hypothesis, action and observation. After two failures on one premise, stop patching and apply **principle-attack-the-premise**. Never retry without new evidence. Binary-search the cause. Form the candidate hypotheses, then rule them out until one survives. Seed them with a trace of the affected subsystem and the **why** skill for regression history. Each pass, take the split that cuts the most remaining problem space, get runtime evidence, eliminate. When program state is unclear, add instrumentation or logging and read it as the code runs. Don't guess. Drive a long or stubborn hunt with a DSH goal (`create_goal`). Confirm the surviving *mechanism* with runtime evidence before step 3's `architect` or an `interrogate` fan-out.
3. Plan the fix. If it crosses a function boundary, `architect` first. Implement locally or, when justified, delegate implementation to a subagent using your configured bug-fix model (default the `code` route from `DSH-MODELS.md`) with a specific scope.
4. Verify on the same surface. The original repro now passes. "Inconclusive" or wrong-surface is not a pass. Flag it. Unit tests show branch behavior, not bug absence.
5. Stage the commits so the failing repro lands before the fix in git history. See the **tdd** skill for the failing-test-first cadence when the bug has a cheap local test path. Skip it when the test would be expensive, integration-heavy, or unclear.
   This is the canonical **sequence-verifiable-units** principle skill, the failing test first and the fix on top.
6. Clean the debugging surface once step 4 passes. Delete the repro script, one-off instrumentation, and temporary logs you created; keep any repro you promoted into the test suite and cite it. Follow the task-scoped cleanup gate in `../SKILL.md`.
7. Run **Opening a PR**.

**Reply:** what was broken, root cause, fix, how you verified. Quote only the decisive before/after lines; identify missing evidence.
