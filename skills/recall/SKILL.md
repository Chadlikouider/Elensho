---
name: recall
description: "Reconstruct your recent research context from chat history, git branches/commits, decision logs, experiment outputs, and paper drafts, then return a tight current-state brief. Use for /recall, 'recall my work on X', 'where did I leave off on this experiment', or 'what have we tried for Y'."
disable-model-invocation: true
---

# Recall

**Rebuild recent working context before starting or resuming a research thread: where things stand, what was tried (including negatives), and what to do next.** Stay on-topic; read only what in-scope threads need.

Context spans two records: **chat history** (what you explored, ruled out, decided) and the **local research record** (git commits/branches, `decisions.tsv`, configs, run/SLURM logs, `.tex`/`.md` drafts). Never reconstruct experimental status from transcripts alone when logs and git state exist on disk. Keep local transcript searches (`~/.cursor/projects/<slug>/agent-transcripts/<uuid>/<uuid>.jsonl` or harness history) strictly scoped to the active workspace unless asked otherwise.

1. **Classify and route.** Resuming one specific chat or branch is `session-pickup`, not `/recall`. If the user already supplied a full state capsule (paths, branch, commit, logs), use it and skip mining.
2. **Lock scope.** Pin time window (default: last 7 days), topic/experiment, and workspace (default: active workspace). State scope back; never silently shrink "all" to "recent N".
3. **Mine recent chats.** When local transcripts exist, fan out parallel fast-model subagents across slices ordered by mtime (`ls -t`), grepping the topic first, reading only matching regions, and skipping the current chat and subagent noise. Each returns per matching chat: topic, goal, hypotheses tested, decisions/dead ends, open questions, artifact pointers (commits, branches, configs, logs), and chat UUID. For 1-2 chats, search directly. Keep raw transcripts inside subagents (**guard-the-context-window**) and size models per **elensho-mode**'s Subagents section.
4. **Sweep the local research record in parallel.** For any named experiment, method, bug, module, or paper section, check git log/branches/stashes, `decisions.tsv` or `.audit/*.tsv`, configs, saved logs/summaries, and draft `.tex`/`.md` files. Null results are findings.
5. **Verify against live disk/git state.** Check every surfaced branch, commit SHA, job status, and log on disk before reporting a run finished or a metric verified.
6. **Write the brief** grouped by thread, staying on-topic.

## Output contract

Lead with capsule, then threads, dead ends, and next move. Cut deeper detail before cutting threads:

- **Capsule:** <=5 bullets on what the thread tests and overall status.
- **Threads:** one line each, prefixed with exactly one tag: `[verified <commit>]`, `[running <job/branch>]`, `[in flight <branch>]`, `[uncommitted]`, `[reverted / negative]`, `[in draft]`, or `[planned]`.
- **Dead ends & recurring problems:** <=5 failed hypotheses, silent bugs, reverts, or confounders.
- **Next move:** one concrete next action (cheap local check vs gated compute run).

Write through **unslop**, citing chat UUIDs and exact commit SHAs or file paths.
