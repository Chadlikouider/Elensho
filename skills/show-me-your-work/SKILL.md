---
name: show-me-your-work
description: "Keep an append-only experiment and decision trail (`decisions.tsv`) for long runs, ablations, hillclimbing, or multi-stage research, then audit it against the transcript and run a cross-model review. Use for /show-me-your-work, unattended runs, or any campaign where you or your advisor need to trace numbers back to commits, configs, and seeds."
disable-model-invocation: true
---

# Show me your work

Keep one canonical, append-only decision and experiment trail.

## The format

A single TSV file, one row per decision or experiment iteration. Cells stay single-line. Evidence is a pointer (commit SHA, config, seed, log/artifact path), never a paragraph.

Copy `references/decision-log-template.tsv` (the header row) to start a clean log. Columns:

- **ts.** ISO8601 UTC timestamp.
- **phase.** The phase or workstream (`baseline`, `pre-flight`, `ablation`, `bug-fix`, `perf`, `eval`, or `start` for run boundaries).
- **decision.** What was chosen, changed, or tested, in one plain line.
- **why.** The hypothesis or reason in plain words. State the mechanism, not jargon.
- **evidence.** Traceable pointers: commit SHA, config path/override, seed(s), and raw log/trace/plot path.
- **result.** Measured outcome with units/spread or check state: `val_f1 81.4+-0.3 (3 seeds) kept`, `reverted (within noise)`, `pre-flight green`, `INCONCLUSIVE`, `blocked`.

An example, plain-spoken so you or your advisor can audit it at a glance:

```
ts	phase	decision	why	evidence	result
2026-05-24T09:02:00Z	baseline	froze val harness on split v2 and ran 3-seed baseline	need noise floor before changing loss	commit 3a9f1c2, configs/base.yaml, seeds 0..2, runs/base_v2/	val_acc 78.2+-0.4, test untouched
2026-05-24T09:40:00Z	pre-flight	ran 2-batch smoke check on new cosine margin loss	catch shape/NaN bugs before 4h GPU run	commit 5d10e8a, scripts/smoke.sh	loss finite, grad norm ok, 14s
2026-05-24T11:15:00Z	ablation	tested temperature 0.05 on val across 3 seeds	sharper logits may separate hard negatives	commit 5d10e8a, tau=0.05, seeds 0..2, runs/tau005/	val_acc 78.4+-0.5, reverted (within noise)
2026-05-24T12:30:00Z	bug-fix	fixed mean-vs-sum loss reduction across grad accum steps	microbatch loss was scaled down 4x	commit 7c21e0a, tests/test_loss.py	repro fixed, re-running baseline
```

## Logging a row

Write each row the way you would brief your advisor or co-author. Plain words, concrete actions, no AI filler (**unslop** applies here too).

Use `scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>`. It stamps UTC `ts`, creates the header on first use, strips stray tabs/newlines, and prefixes formula-leading chars (`=`, `+`, `-`, `@`) with a single quote so spreadsheet viewers stay safe.

Log every meaningful checkpoint: frozen baselines, pre-flight checks, each experiment or hillclimb attempt (including negative results and reverts, so nothing gets cherry-picked), forks chosen, bugs uncovered, and gated pauses. Skip trivial file reads.

A run is one agent conversation, including later turns. A pickup, replacement agent, or new chat starts a new run. When a run appends to an existing log, its first row uses phase `start` (and again after another run's `start` row), naming the preceding `ts` range written by other runs and identifying this run in `evidence`. Reserve phase `start` for run boundaries only.

## Where it lives

By default keep the log out of git at `decisions.tsv` (or `.audit/<experiment-slug>.tsv` when multiple campaigns run concurrently). Commit it when it serves as paper-grade provenance for co-authors or an artifact release.

## Rules

- **Append-only.** Never edit or delete earlier rows, especially negative results or reverted runs. Supersede a wrong entry with a new row explaining what actually happened.
- **Reproducible evidence.** Prefer committed scripts, frozen configs, and saved logs over ephemeral terminal output (**encode-lessons-in-structure**).

## Audit the log against the transcript

Before handing back a long run, verify the log matches reality. Read this run's transcript in the active workspace's `agent-transcripts/` directory (never glob across unrelated projects). Walk every stretch written by this run (from each of its `start` rows, or row 1 if it created the file, to the next `start` row of another run):

- Confirm each row maps to a real decision or run in the transcript.
- Confirm each commit SHA, config, seed, and artifact path in `evidence` exists and matches the reported `result`.
- Add any missing pivot, failed hypothesis, or silent-bug discovery that shaped the work.

Never rewrite history: append a superseding row if a prior row misstated an outcome or pointer.

## Cross-model review of the trail

Before handing back, spawn a subagent on another vendor's model than the one that did the work (self-review is not a substitute). Pick its reasoning level per the Subagents section of **rstack-mode**. The reviewer reads the trail and transcript and flags:

- Reported numbers lacking seed spread, baseline parity, or traceable commit/config/log pointers.
- Verification or pre-flight steps skipped or claimed without real evidence.
- Methodological risks (tuning creep, subtle leakage, silent protocol drift, cherry-picked runs).
- Gaps a human would miss on a quick skim.

Every reply for a run with a trail ends with an **Attention** section: first line `reviewed by <model>`, followed by concrete flags referencing row timestamps or moments (`No flags` is valid; omitting the model name is not).

## Reviewing and composing

View in a terminal with `column -s$'\t' -t decisions.tsv`. Other skills and playbooks route their trail here instead of inventing a parallel format.
