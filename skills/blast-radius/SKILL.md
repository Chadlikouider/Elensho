---
name: blast-radius
description: "Find what a change to experiment code, preprocessing, configs, or C++/PyTorch modules could silently break downstream (caches, checkpoints, RNG order, dtypes, eval scripts, baselines), and prove the key safety fact by running real code. Use for /blast-radius, 'what could this break', or auditing a risky diff before trusting results or launching runs."
disable-model-invocation: true
---

# Blast radius

Find what a change silently breaks outside the diff before you trust new numbers or launch expensive runs.

Companion to `how` and `why`. `how` explains what the code does. `why` explains why it is shaped that way. `blast-radius` finds silent downstream breakage that grep misses.

Listing callers is not the job. The job is the breakage that never throws an exception and quietly invalidates comparisons, checkpoints, or paper tables.

## Do not trust your own writeup

A blast-radius writeup that sounds plausible is worthless. Find the one or two facts the change's safety depends on and prove them by running code.

### How sure are you

For each safety-critical fact, push it as far down this ladder as is cheap, and state where you stopped:

1. You said so. Worthless on its own.
2. You pointed at the line (`file:line` or installed library source).
3. You walked the failure path step by step and showed it cannot reach.
4. You ran it. A small script or test exercises the real code and fails loud if you are wrong.
5. You verified it end-to-end on the real pipeline, checkpoint, or dataset slice.

Step 4 is usually a short local script that loads the real config, model, checkpoint, or C++ extension and checks exact outputs.

## Steps

1. **Read the full change.** Inspect the diff, changed/deleted symbols, config defaults, and implicit side effects (order of operations, dtype promotion, state mutations).
2. **Find the one fact safety depends on.** Most risky-looking changes are safe because of a single invariant (for example, "the refactored collate function produces bitwise-identical padded tensors and masks for every batch length"). Identify that fact first and spend your effort proving or refuting it.
3. **Hunt where grep stops.** Check research failure surfaces that symbol search misses:
   - **Cached artifacts and checkpoints:** serialized tensors, token caches, preprocessed datasets, state_dict keys, buffer shapes, or binary C++ layouts written by older commits.
   - **RNG and determinism:** changes in random call order, worker seeding, or data shuffling that silently alter trajectories or split assignments.
   - **Tensor semantics:** implicit broadcasting, silent dtype casts (`fp32` -> `bf16` or `int64` -> `int32`), reduction axis/mean-vs-sum changes, contiguous/stride assumptions in C++/CUDA extensions.
   - **Evaluation and baseline parity:** shared helpers called by both your method and baselines, metric aggregation, train/val/test split boundaries, plotting/table scripts reading log column names.
   - **External dependencies:** pinned PyTorch/CUDA/NumPy/library behavior in the actual installed environment.
4. **Be honest about each risk.** Estimate likelihood and impact (wrong paper number vs loud crash). Keep confirmed risks; list checked-and-cleared items separately with `file:line` citations. Never invent a caller or API.
5. **Prove the key fact by running code.** Write and run a small local check against the real code/data/checkpoint and paste its output verbatim.
6. **Fan out for wide changes.** For a sweeping pipeline change, run it as an `arena` across models so different models catch different blind spots.

## What to hand back

- **What it does.** What changed, including implicit behavioral effects.
- **The one fact it is safe because of.** State it, report how far down the 1-5 ladder you proved it, and paste the proof (or mark it **unproven**).
- **Confirmed risks.** How each breaks, `file:line`, likelihood and impact (including whether prior checkpoints/results are invalidated), and proof or check command.
- **Cleared.** What you checked and why it is safe.
- **Before launching runs / trusting results.** The cheapest executable check or assertion that guards the real risk, including any script you wrote.

Write through `unslop` and cite real files and outputs.

**Reply:** the writeup above, with the key safety fact either proven or marked unproven.
