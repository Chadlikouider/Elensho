---
name: correct
description: "Turn repeated agent or research-code mistakes in a paper-grade repo into structural checks (architecture, typed configs, shape/leakage assertions, pre-flight scripts) so the next run cannot silently repeat them. Prove each check fails on a real past mistake. Use for /correct."
disable-model-invocation: true
---

# Correct

When the same mistake recurs in paper-grade code (wrong loss axis, missing seed, stale config key, leaky split, unsynchronized timing, shape mismatch), modify the repo so the next run cannot silently repeat it. Leave throwaway exploratory scripts alone unless promoting them.

Assume every agent sees only opened files, copies the nearest example, and takes the shortest non-crashing path. Make locally plausible mistakes fail loudly.

## Find mistake classes

Read recent commits, reverts, `decisions.tsv`, experiment notes, agent instructions, and workaround comments. Group mistakes into classes: count any mistake that happened twice, or once if it could silently invalidate a paper result.

## Fix at the highest level that works

1. **Architecture:** give each config schema, dataset split, metric, and seed setup one source of truth; delete stale eval scripts and dead baselines an agent might copy.
2. **Types, schemas, assertions:** reject unknown config keys strictly, assert tensor shapes/dtypes/device/finiteness at boundaries, assert disjoint train/val/test IDs before training, and use strong types in C++ and typed Python.
3. **Cheap pre-flight check or unit test:** add a fast local check (1-batch smoke run, gradcheck, golden-seed equivalence, leakage check) before expensive jobs; fix or delete tests that still pass when math or contracts break.
4. **Prose rules last:** only for judgment calls, since prose fails silently when skipped.

## Fix, prove, and track

Fix the highest-impact classes now in one small commit per class. Prove each new check fails on a real past mistake (reproduce the bad commit or inject the exact bug on scratch, verify it fails, revert the break). Keep checks runnable via one local command.

Maintain a short table in `AGENTS.md` or `CLAUDE.md` pairing each active rule with its enforcing script, assertion, or schema. On any correction for an unenforced rule, promote it to code in the same change. Drop prose rules once the codebase makes the mistake impossible.

**Reply:** each class with evidence, enforcement level chosen, proof it catches the past mistake, and why higher levels did not apply.
