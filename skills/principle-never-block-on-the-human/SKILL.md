---
name: principle-never-block-on-the-human
description: "Apply when tempted to ask 'should I do X?' on cheap, reversible local work, while still pausing for expensive compute jobs, artifact deletions, or evaluation-protocol changes."
disable-model-invocation: true
---

# Never Block on the Human

Keep cheap, reversible local work moving without asking, and pause where mistakes waste compute, lose data, or compromise validity.

- **Proceed without asking:** local code edits, unit tests, 1-2 batch sanity checks, reading logs, analysis scripts, and quick local prototypes. Do it, verify it, and present the result with your reasoning.
- **Always pause for confirmation:**
  - Slow or expensive compute jobs (multi-hour training, large sweeps, multi-GPU or SLURM submissions) unless pre-authorized with a budget.
  - Deleting experiment results, checkpoints, raw logs, datasets, or caches.
  - Changing an evaluation protocol, split, metric, or baseline setup, or evaluating on a sealed held-out test split.
  - Force-pushing shared branches or sending external messages/artifacts.
- Research direction, paper scope, and compute budgets belong to the user.
