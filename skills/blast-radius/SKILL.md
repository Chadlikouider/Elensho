---
name: blast-radius
description: "Find what a change to experiment code, preprocessing, configs, or C++/PyTorch modules could silently break downstream (caches, checkpoints, RNG order, dtypes, eval scripts, baselines), and prove the key safety fact by running real code. Use for /blast-radius, 'what could this break', or auditing a risky diff before trusting results or launching runs."
disable-model-invocation: true
---

# Blast radius

Find what a change silently breaks outside the diff before trusting new numbers or launching runs. Companion to `how` (what it does) and `why` (why it is shaped that way): grep finds callers; this finds silent breakage that never throws an exception and corrupts comparisons, checkpoints, or tables.

## Prove the safety fact

A plausible-sounding writeup is worthless. Find the 1-2 facts safety depends on and push each as far down this ladder as is cheap, stating where you stopped:

1. Claimed only (worthless alone).
2. Cited exact `file:line` or installed library source.
3. Walked the failure path step by step and showed it is unreachable.
4. Ran a small local script/test calling the real config, model, checkpoint, or C++ extension that fails loud if wrong.
5. Verified end-to-end on the real pipeline, checkpoint, or dataset slice.

## Steps

1. **Read the change.** Inspect the diff, changed/deleted symbols, config defaults, and implicit side effects (op order, dtype promotion, state mutation).
2. **Identify the key safety fact.** Most risky diffs hinge on one invariant (e.g., "the refactored collate function produces bitwise-identical padded tensors and masks for every batch length"). Focus here before listing maybes.
3. **Check failure surfaces grep misses:**
   - **Caches & checkpoints:** serialized tensors, token caches, preprocessed data, `state_dict` keys, buffer shapes, or binary C++ layouts from older commits.
   - **RNG & determinism:** altered random call order, worker seeding, or shuffling changing trajectories or splits.
   - **Tensor semantics:** implicit broadcasting, silent dtype casts (`fp32` -> `bf16`, `int64` -> `int32`), reduction axis/mean-vs-sum changes, contiguous/stride assumptions in C++/CUDA.
   - **Eval & baselines:** shared helpers used by both method and baselines, metric aggregation, split boundaries, plotting/table scripts reading log columns.
   - **Dependencies:** pinned PyTorch/CUDA/NumPy/library behavior in the installed environment.
4. **Assess risks honestly.** Estimate likelihood and impact (wrong paper number vs loud crash). Separate confirmed risks from checked-and-cleared items with `file:line` citations; never invent callers or APIs.
5. **Prove it by running code.** Run a small local check against real code/data/checkpoints and paste output verbatim.
6. **Fan out wide changes.** For sweeping pipeline edits, run as an `arena` across models so each catches different blind spots.

## Output

Write through `unslop`, citing real files and outputs:

- **What it does:** changes plus implicit behavioral effects.
- **Key safety fact:** the invariant, ladder level (1-5), and verbatim proof (or **unproven**).
- **Confirmed risks:** failure mode, `file:line`, likelihood/impact (including invalidated checkpoints/results), and proof/check command.
- **Cleared:** checked items and why they are safe.
- **Before launching runs / trusting results:** cheapest executable check or assertion guarding the real risk, including any script written.
