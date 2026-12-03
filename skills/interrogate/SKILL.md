---
name: interrogate
description: "Adversarial multi-model review that tries to break experiment code, evaluation setups, or paper claims like a sceptical peer reviewer. Code findings must be proven with a run; paper/setup findings must cite exact code, configs, or raw logs. Use for /interrogate, 'stress test this experiment', 'audit these claims', 'reviewer 2 this', or 'find blind spots'."
disable-model-invocation: true
---

# Interrogate

Adversaries try to break an experiment, codebase, evaluation protocol, or paper draft. Report verified findings only. Do not apply fixes.

## Frame

Determine the scope (what the user named, or the current branch diff + working tree) and pick the mode (or both if the scope spans code and a draft):

- **Code & Experiment mode:** stress-testing training/eval code, C++/CUDA kernels, data pipelines, configs, or baselines.
- **Claims & Draft mode:** reviewing a LaTeX paper section, table, figure, rebuttal, or experimental setup like a sceptical peer reviewer, cross-checking every claim against the real code, configs, and saved run logs.

Restate the research intent and claims with **in-your-own-words** from the user's message, commits, configs, or draft. Ask the user if the intent or claim scope is unclear.

## Fan out

Run Phase A steps 3 and 4 and Phase B of **arena**, with four changes. Read the `interrogate reviewers` line in `~/.cursor/rules/rstack-models.mdc` in place of `arena runners`. Copy the scope's uncommitted changes into each worktree (for Code mode; Claims mode can run read-only against the same workspace and artifacts). Spawn each adversary as `generalPurpose`.

Give each adversary the scope, the restated intent, and the matching brief:

**Code & Experiment brief:**

> Break this experiment or code change. Hunt for bugs that silently invalidate research results: train/val/test leakage, wrong loss reduction or metric aggregation, broken or untuned baselines, seed/determinism bugs, unintended tensor broadcasting or dtype casts, stale caches, unsynchronized GPU timing, C++/CUDA edge cases, or config mismatches. Prove every finding with a cheap local run against the real code (a failing test, minimal repro script, or command output showing the wrong behavior). Keep repros in your own worktree; never launch expensive cluster jobs. Report each finding with a title, exact command, observed output, and expected output. Omit anything you did not prove by running it (no style nitpicks or speculative risks). No findings is a valid result.

**Claims & Draft brief:**

> Act as a rigorous, sceptical peer reviewer auditing these paper claims, tables, figures, and experimental setup against the actual repo code, configs, and raw run logs. Hunt for: claims broader than what the experiments actually test, table/plot numbers that disagree with saved logs or lack multi-seed variance, unfair baseline tuning or mismatched compute/data budgets, leakage between tuning and test splits, missing ablations or confounders, hidden failure cases, or mismatched notation/equations vs the code implementation. Every finding must cite exact evidence (`file:line` in the draft AND the contradicting `file:line`, config key, or raw log value in the repo, plus any verification command run). Drop vague complaints without concrete evidence. No findings is a valid result.

## Verify

Verify every finding yourself before keeping it (per arena Phase F):

- In **Code & Experiment mode**, rerun each finding's command and keep it only if the output reproduces the failure and actually breaks the stated intent or scientific validity.
- In **Claims & Draft mode**, open both the cited draft passage and the cited code/config/log lines (and run any check script) to confirm the contradiction or methodological gap is real.

Drop unverified or speculative findings, and merge findings that share a root cause. Skip arena Phases C, D, and E: different models catch different blind spots, so keep every verified finding across all adversaries.

## Output

- **Mode & Intent:** Code & Experiment, Claims & Draft, or both, plus the restated intent/claims.
- **Verified Findings:** ranked by severity (invalidates paper claim > corrupts numbers > edge-case bug), each with exact evidence (repro command + output, or draft vs code/log citations), why it breaks validity, and which adversaries caught it. State "No verified findings" when none survive.
- **Dropped:** per adversary, the count of dropped findings and why.
