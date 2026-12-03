---
name: correct
description: "Turn repeated agent or research-code mistakes in a paper-grade repo into structural checks (architecture, typed configs, shape/leakage assertions, pre-flight scripts) so the next run cannot silently repeat them. Prove each check fails on a real past mistake. Use for /correct."
disable-model-invocation: true
---

# Correct

When you keep catching the same mistake in this repo (wrong loss axis, missing seed, stale config key, leaky split, unsynchronized timing, mismatched tensor shape), change the paper-grade codebase so the next agent or run cannot silently repeat it. Leave throwaway exploratory scripts alone unless they are being promoted.

Assume every contributor or agent sees only the files it opened, copies the nearest example, and takes the shortest path that runs without crashing. Design the repo so a change that looks right locally cannot silently produce wrong research results.

## Find the mistake classes

Read recent commits, reverts, `decisions.tsv` logs, experiment notes, agent instruction files, and workaround comments. Group recurring mistakes into classes. A class counts once it has happened twice, or once if it could silently invalidate a paper result.

## Fix each class at the highest level that works

1. **Eliminate it with architecture.** Give each config schema, dataset split, metric definition, and seed setup one source of truth. Delete old eval scripts and dead baseline paths an agent might copy by mistake.
2. **Enforce it with types, schemas, or runtime assertions.** Reject unknown config keys strictly (no silent ignored typos), assert tensor shapes/dtypes/device/finiteness at module boundaries, assert disjoint train/val/test IDs before training starts, and use strong types in C++ and typed Python.
3. **Encode it in a cheap pre-flight check or unit test.** Add a fast local check (1-batch smoke run, gradient check, golden-seed equivalence test, leakage check) that runs before expensive jobs. Delete or fix any test that still passes when the math or contract breaks.
4. **Write agent rules or notes last, only for judgment calls.** Prose does not fail loudly when skipped.

## Fix and prove

Fix the highest-impact classes now, one small commit per class. Prove each new check fails on a real past mistake (reproduce the bad commit or inject the exact bug in a scratch change, observe the failure, then revert the scratch break). Keep the check runnable via one local command.

## Keep the rule table

Maintain a short table in the repo's agent instruction file (`AGENTS.md` or `CLAUDE.md`) pairing each active rule with the script, assertion, or schema that enforces it. When corrected on a rule that has no enforcement yet, promote it to code in the same change. Drop prose rules once the codebase makes the mistake impossible.

**Reply:** each mistake class with its evidence, the enforcement level chosen, proof that the check catches the past mistake, and why any higher level did not apply.
