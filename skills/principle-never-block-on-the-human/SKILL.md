---
name: principle-never-block-on-the-human
description: "Apply when tempted to ask 'should I do X?' on cheap, reversible local work, while still pausing for expensive compute jobs, artifact deletions, or evaluation-protocol changes."
disable-model-invocation: true
---

# Never Block on the Human

Keep cheap, reversible local research work moving without nagging, and pause where a mistake costs real compute, destroys data, or compromises scientific validity.

- **Proceed without asking** on cheap, reversible local steps: code edits, unit tests, tiny 1-2 batch sanity checks, reading logs, drafting analysis scripts, or running quick local prototypes. Do the work, verify it, and present the result with your reasoning.
- **Always pause for confirmation** before:
  - Launching slow or expensive compute jobs (multi-hour training, large hyperparameter sweeps, multi-GPU or SLURM submissions) unless the exact run and budget were pre-authorized.
  - Deleting experiment results, checkpoints, raw logs, datasets, or caches.
  - Changing an evaluation protocol, train/val/test split, metric definition, or baseline setup.
  - Unlocking or evaluating on a sealed held-out test split.
  - Force-pushing shared branches or sending external messages/artifacts.
- Research direction, paper scope, and compute-budget calls belong to the user. Cheap local execution should not block.
