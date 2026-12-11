### Session pickup

**You own the resume point. Read the prior trail; don't redo it.**

1. **Locate the prior trail:** a local transcript under the active workspace's `agent-transcripts/` directory (path from system prompt; never glob `~/.cursor/projects/*/` across workspaces), a `decisions.tsv`, or a git branch. Read metadata and recent messages first, then scan back for decision points. Parse long transcripts in a subagent (**principle-guard-the-context-window**) and keep the reduced timeline in the main thread.
2. **Reconstruct state** from branch/worktree, `git log`/`git diff` vs base, open todos, and recorded decisions. Treat the trail as authoritative rather than re-deriving it.
3. **Diff done vs pending.** Name the resume point; do not re-run finished repros or redo verified work.
4. **Route remaining work** to the matching playbook and state the verdict: continue execution, deliver recommendation, ratify/override a prior conclusion, or postmortem a failed run. Pickup ends here; the routed playbook owns the rest.
5. **Verify inherited claims on real artifacts** (**principle-prove-it-works**). Prior self-reports are not proof.

**Reply:** where the prior agent stopped, what you inherited vs redid (ideally nothing), the resume point, and the outcome.
