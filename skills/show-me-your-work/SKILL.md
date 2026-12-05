---
name: show-me-your-work
description: "Keep an append-only experiment and decision trail (`decisions.tsv`) for long runs, ablations, hillclimbing, or multi-stage research, then audit it against the transcript and run a cross-model review. Use for /show-me-your-work, unattended runs, or any campaign where you or your advisor need to trace numbers back to commits, configs, and seeds."
disable-model-invocation: true
---

# Show me your work

Keep one canonical, append-only decision and experiment trail.

## Format

One single-line TSV row per decision or experiment iteration. Start from `references/decision-log-template.tsv`. Columns:

- **ts:** ISO8601 UTC timestamp.
- **phase:** workstream (`baseline`, `pre-flight`, `ablation`, `bug-fix`, `perf`, `eval`, or `start` for run boundaries only).
- **decision:** one plain line stating what was chosen, changed, or tested.
- **why:** hypothesis or mechanism in plain words.
- **evidence:** pointers only (commit SHA, config/overrides, seed(s), raw log/trace/plot path), never prose.
- **result:** outcome with units/spread or check state (`val_f1 81.4+-0.3 (3 seeds) kept`, `reverted (within noise)`, `pre-flight green`, `INCONCLUSIVE`, `blocked`).

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	baseline	froze val harness on split v2 and ran 3-seed baseline	need noise floor before changing loss	commit 3a9f1c2, configs/base.yaml, seeds 0..2, runs/base_v2/	val_acc 78.2+-0.4, test untouched
2026-05-24T09:40:00Z	pre-flight	ran 2-batch smoke check on new cosine margin loss	catch shape/NaN bugs before 4h GPU run	commit 5d10e8a, scripts/smoke.sh	loss finite, grad norm ok, 14s
2026-05-24T11:15:00Z	ablation	tested temperature 0.05 on val across 3 seeds	sharper logits may separate hard negatives	commit 5d10e8a, tau=0.05, seeds 0..2, runs/tau005/	val_acc 78.4+-0.5, reverted (within noise)
2026-05-24T12:30:00Z	bug-fix	fixed mean-vs-sum loss reduction across grad accum steps	microbatch loss was scaled down 4x	commit 7c21e0a, tests/test_loss.py	repro fixed, re-running baseline
```

## Logging

Write plain, advisor-ready entries through **unslop** using `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>` (stamps UTC `ts`, writes header on first use, strips tabs/newlines, prefixes `=`, `+`, `-`, `@` with `'`).

Log meaningful checkpoints: frozen baselines, pre-flight checks, every experiment/hillclimb try (including negative results and reverts), forks, bugs, and gated pauses. Skip trivial reads.

A run is one conversation (including later turns); pickups, replacements, or new chats start a new run. When appending to an existing log (or after another run's `start` row), write a `start` row naming the prior foreign `ts` range and this run's ID in `evidence`.

## Location and rules

Keep out of git by default at `decisions.tsv` (or `.audit/<experiment-slug>.tsv` for parallel campaigns). Commit when needed for paper-grade provenance.

- **Append-only.** Never edit or delete prior rows (especially negative results); append a superseding row to correct mistakes.
- **Reproducible evidence.** Prefer committed scripts, frozen configs, and saved logs over ephemeral terminal output (**encode-lessons-in-structure**).

## Transcript audit

Before handing back a long run, audit this run's stretches (each `start` row, or row 1 if created here, up to the next foreign `start` row) against the transcript in the active workspace's `agent-transcripts/` directory (never glob across unrelated projects):

- Confirm every row maps to a real action/decision and every `evidence` pointer resolves and matches `result`.
- Append any missing pivot, failed hypothesis, or silent-bug discovery, and supersede any misstated row without editing history.

## Cross-model review

Before handing back, spawn a subagent on another vendor's model (never self-review), sized per **elensho-mode**'s Subagents section, to scan the trail and transcript for:

- Numbers missing seed spread, baseline parity, or traceable commit/config/log pointers.
- Skipped or unproven pre-flight/verification checks.
- Methodological risks (tuning creep, leakage, silent protocol drift, cherry-picking) or overlooked gaps.

End every reply for a trailed run with an **Attention** section: first line `reviewed by <model>`, then flags citing row timestamps/moments (`No flags` is valid; omitting the model name is not).

View in terminal with `column -s$'\t' -t decisions.tsv`. Other skills reference this skill rather than restating columns.
