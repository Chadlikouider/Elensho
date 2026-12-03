---
name: recall
description: "Reconstruct your recent research context from chat history, git branches/commits, decision logs, experiment outputs, and paper drafts, then return a tight current-state brief. Use for /recall, 'recall my work on X', 'where did I leave off on this experiment', or 'what have we tried for Y'."
disable-model-invocation: true
---

# Recall

**Before starting or resuming a research thread, rebuild your recent working context and return a tight brief of where things stand, what has already been tried (including negative results), and what to do next.**

Keep it tight and on-topic. Read only what the in-scope threads need, then stop.

Your context lives in two records. Your **chat history** holds what you explored, ruled out, and decided. Your **local research record** holds the durable state in the repo: git commits and branches, `decisions.tsv` trails, experiment configs, saved run logs/metrics, SLURM job logs, and paper/LaTeX drafts or notes. Never reconstruct experimental status from chat transcripts alone when actual logs and git state exist on disk.

Where transcripts exist locally (such as `~/.cursor/projects/<slug>/agent-transcripts/<uuid>/<uuid>.jsonl`, or the harness's session history), keep searches strictly scoped to the active workspace unless asked otherwise.

1. **Classify, then route.** Resuming one specific prior chat or branch is the `session-pickup` playbook, not `/recall`. Catching up on only the current chat since your last message is `/ketchup`. If the user already gave a full state capsule (paths, branch, commit, run logs), use it and skip mining.
2. **Lock the scope before searching.** Pin the time window (default: last 7 days if unspecified), the topic/experiment if named, and the workspace (default: active workspace only). State the scope back. Never silently shrink "all" to "recent N".
3. **Mine recent chat history.** When local transcripts exist, spawn parallel subagents on a fast model across slices of recent transcripts, ordered by modification time (`ls -t`), grepping the topic first and reading only matching regions while skipping the current chat and subagent chatter. Each returns one compact block per chat: topic, goal, hypotheses tested, decisions/dead ends, open questions, and artifact pointers (commits, branches, configs, log paths), citing the chat UUID. For 1-2 chats, search directly. Keep raw transcripts inside subagents (**guard-the-context-window**). Pick each subagent's reasoning level per the Subagents section of **rstack-mode**.
4. **Sweep the local research record in parallel.** Whenever the topic names an experiment, method, bug, module, or paper section, check git log/branches/stashes, `decisions.tsv` or `.audit/*.tsv`, relevant configs, saved run logs/summaries, and draft `.tex`/`.md` files. Null results are findings.
5. **Verify against live disk/git state.** Check every branch, commit SHA, job status, or log file surfaced by mining against real `git` state and actual files on disk. Do not report a run as finished or a metric as verified unless the artifact confirms it.
6. **Write the brief to the contract below.** Group by thread and stay on the named topic.

## Output contract

Lead with the capsule, then thread status, then dead ends/problems, then the single next move. Cut deeper detail before cutting threads.

- **Capsule.** At most 5 bullets: what this research thread is testing and where it stands overall.
- **Threads.** One line each, prefixed with exactly one status tag: `[verified <commit>]`, `[running <job/branch>]`, `[in flight <branch>]`, `[uncommitted]`, `[reverted / negative]`, `[in draft]`, or `[planned]`. Tag every thread.
- **Dead ends and recurring problems.** At most 5: failed hypotheses, silent bugs hit, reverted changes, and open confounders so the next step does not repeat them.
- **Next move.** One concrete next action (noting whether it is a cheap local check or a gated compute run).

Write through **unslop**, cite chat findings by UUID and disk findings by commit SHA or exact file path.

**Reply:** the brief, to the contract above.
