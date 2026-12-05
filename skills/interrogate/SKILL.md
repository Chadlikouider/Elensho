---
name: interrogate
description: "Adversarial multi-model review that tries to break experiment code, evaluation setups, or paper claims like a sceptical peer reviewer. Code findings must be proven with a run; paper/setup findings must cite exact code, configs, or raw logs. Use for /interrogate, 'stress test this experiment', 'audit these claims', 'reviewer 2 this', or 'find blind spots'."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break an experiment, codebase, evaluation protocol, or paper draft. Report verified findings only. Do not apply fixes.

## Frame

Set scope (user-named target, or branch diff + working tree) and mode (one or both):

- **Code & Experiment:** training/eval code, C++/CUDA kernels, data pipelines, configs, baselines.
- **Claims & Draft:** LaTeX paper sections, tables, figures, rebuttals, or experimental setup audited against actual code, configs, and saved logs.

Restate the intent/claims via **in-your-own-words** from the prompt, commits, configs, or draft; ask if unclear.

## Fan out

Run **arena** Phase A (steps 3-4) and Phase B with four changes: read `interrogate reviewers` from `~/.cursor/rules/elensho-models.mdc` instead of `arena runners`; copy uncommitted edits into each worktree (Code mode; Claims mode can run read-only on the workspace); spawn each adversary as `generalPurpose`; pass scope, restated intent, and the matching brief:

**Code & Experiment brief:**

> Break this experiment or code change. Hunt for bugs that silently invalidate results: train/val/test leakage, wrong loss reduction or metric aggregation, broken or untuned baselines, seed/determinism bugs, unintended broadcasting or dtype casts, stale caches, unsynchronized GPU timing, C++/CUDA edge cases, or config mismatches. Prove every finding with a cheap local run against real code (failing test, minimal repro, or command output). Keep repros in your worktree; never launch expensive cluster jobs. Report title, exact command, observed output, and expected output. Omit unproven claims, style nitpicks, and speculative risks. No findings is valid.

**Claims & Draft brief:**

> Audit these paper claims, tables, figures, and experimental setup like a sceptical peer reviewer against the actual repo code, configs, and raw logs. Hunt for: claims broader than what experiments test, numbers disagreeing with logs or missing multi-seed variance, unfair baseline tuning or mismatched compute/data budgets, tuning/test leakage, missing ablations or confounders, hidden failure cases, or equation/code mismatches. Cite exact evidence (`file:line` in draft AND contradicting `file:line`, config key, or raw log value, plus any check command). Drop vague unproven complaints. No findings is valid.

## Verify

Independently verify every finding before keeping it (per arena Phase F):

- **Code & Experiment:** rerun each command; keep only if it reproduces a failure breaking intent or scientific validity.
- **Claims & Draft:** inspect both cited draft lines and cited code/config/log lines (and run any check script) to confirm the contradiction or gap.

Drop unproven findings and merge shared root causes. Skip arena Phases C, D, and E so every verified finding across adversaries survives.

## Output

- **Mode & Intent:** selected mode(s) and restated intent/claims.
- **Verified Findings:** ranked by severity (invalidates paper claim > corrupts numbers > edge-case bug) with exact evidence (repro command + output, or draft vs code/log citations), impact, and which adversaries found it (or "No verified findings").
- **Dropped:** count and reason per adversary.
