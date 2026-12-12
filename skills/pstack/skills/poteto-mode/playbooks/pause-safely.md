### Pause safely

**You own a clean stop. Leave a checkpoint a cold-start agent can resume from.** This is explicit only. On "keep going", "going to bed, keep going", or "don't stop", do not pause.

1. Stop at a safe boundary. Finish the current atomic step or back out of it. Start nothing new, and request worker handoffs before stopping them. Reconcile each manifest per ../worker.md; mark missing reports unresolved.
2. Take no irreversible action to pause. No PR and no push unless you already had one out.
3. Save scoped work without staging unrelated edits. Commit only if specifically authorized; otherwise preserve the working tree.
4. Record the workspace, task ID, scope, original requirements, evidence per item, failed hypotheses, pending checks, worker manifests and next safe action in the existing trail or a private system-temp checkpoint. Before compaction use the same checkpoint. For read-only work return it in chat; never write secrets.

**Reply:** where you are in the loop, what's on disk versus still in your head (paths, no diff dumps), the commits you made and whether the tree is clean, and the first action on resume. This is a pause, not a final report.
