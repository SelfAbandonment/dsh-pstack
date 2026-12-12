### Session pickup

**You own the resume point. Read the prior trail, don't redo it.**

0. Read ../worker.md recovery rules. Match workspace, task and current authorization. Reconcile parent and worker manifests, pending checks and failed attempts. Never clean unrelated or active tasks.
1. Locate the prior trail. A local transcript under the active workspace's `agent-transcripts/` directory (the system prompt names the path. Do not glob across other workspaces' session stores, that crosses workspace boundaries and reads private chats from unrelated projects), a cloud-agent URL, or a pushed branch. Read the metadata overview and last messages first, then scan back for the decision points. Parse a long transcript in a subagent and keep the reduced timeline in the main thread (the **principle-guard-the-context-window** skill). Pick each subagent's reasoning level for the job, per the Subagents section.
2. Reconstruct operational state. The branch and worktree, what already landed (`git log`, `git diff` against the base), the open todos, the decisions made. The prior trail is authoritative input. Resist the bias to re-derive it.
3. Compare the checkpoint to live files and pending requirements. Reuse valid evidence, rerun only stale, missing or affected checks; never trust prior claims alone.
4. Route the remaining work to the matching playbook and pick the verdict: continue the execution, ship a finished recommendation, ratify or override a prior conclusion, or postmortem a failed run. Pass the checklist and unresolved artifacts to the chosen playbook; retain responsibility for step 5 and cleanup.
5. Verify the inherited claims against the original goal on the real artifact (the **principle-prove-it-works** skill). A passing prior self-report is not the proof.

**Reply:** where the prior agent stopped, what you inherited vs redid (ideally nothing redone), the resume point, and the outcome.
