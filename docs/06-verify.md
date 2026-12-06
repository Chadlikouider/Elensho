# Verify

In this page you run a cheap local check before a GPU or SLURM job, honor the pause gates, and vet a number, a blast radius, or a claim.

## A cheap check before the job

[`/elensho-mode`](../skills/elensho-mode/SKILL.md) requires a local pre-flight before multi-GPU training, a SLURM array, or a large sweep. Use a tiny batch and 1-2 steps. Check shape, dtype, loss, the eval path, and the output path.

```text
/elensho-mode paper-grade. 2-step smoke check, batch size 2, seed 0. done when the log shows a finite loss, the right shapes, and the output path. stop before sbatch.
```

That is the pre-flight inside [Feature](../skills/elensho-mode/playbooks/feature.md), [Hillclimb](../skills/elensho-mode/playbooks/hillclimb.md), and [Autonomous run](../skills/elensho-mode/playbooks/autonomous-run.md), and the expensive job waits until you confirm it.

A measured slowdown routes to [Perf issue](../skills/elensho-mode/playbooks/perf-issue.md). Iterating one val metric routes to [Hillclimb](../skills/elensho-mode/playbooks/hillclimb.md), which freezes the val harness and leaves the test set sealed. The same check across many configs is [`/swarm`](../skills/swarm/SKILL.md).

## Pause gates

[Never block on the human](../skills/principle-never-block-on-the-human/SKILL.md) keeps cheap local work moving. Local edits, unit tests, 1-2 batch checks, log reading, and toy runs proceed.

Pause before:

- a multi-hour, multi-GPU, or SLURM job, unless you already named a budget
- deleting results, checkpoints, raw logs, datasets, or caches
- changing an eval protocol, split, metric, or baseline, or touching a sealed test set
- force-pushing a shared branch, or publishing an artifact or a message

"Run until done" keeps cheap local iteration inside the compute cap you stated. Deletes and protocol changes wait for your confirmation even inside that cap.

[Pause safely](../skills/elensho-mode/playbooks/pause-safely.md) is how you stop the session. It commits uncommitted edits as one `wip:` commit and writes a resume note.

```text
/elensho-mode paper-grade. keep going until the 2-batch loss matches the hand-reduced reference. local GPU only. log decisions.tsv. no deletes and no split changes.
```

That is an [Autonomous run](../skills/elensho-mode/playbooks/autonomous-run.md) inside the cap you set, and [`/show-me-your-work`](../skills/show-me-your-work/SKILL.md) appends `decisions.tsv` with the commit, config, seed, and artifact path.

## Vet a number

Label a single exploratory run as such. A reported number gets the full checklist, including silent errors and proof the measured work actually ran. [Explain the number](../skills/principle-explain-the-number/SKILL.md) asks what else the figure could be, including leakage, a single seed, or an untuned baseline. [Perf issue](../skills/elensho-mode/playbooks/perf-issue.md) and [Hillclimb](../skills/elensho-mode/playbooks/hillclimb.md) both run this checklist.

```text
/benchmark-checklist the val accuracy in runs/seed-0/log.txt. name the seed spread and the limiter before this number enters a table.
```

[`/benchmark-checklist`](../skills/benchmark-checklist/SKILL.md) vets that log from a real run and returns a verdict with spread, limiter, commit, and config, or calls it inconclusive when the limiter is unknown, a baseline is untuned, the error or did-the-work check was skipped, or the seed spread is missing on a close call.

## Vet a blast radius

```text
/blast-radius of reseeding the dataloader. what happens to cached features and existing checkpoints?
```

[`/blast-radius`](../skills/blast-radius/SKILL.md) finds silent downstream breakage and proves the key safety fact by running code.

## Vet a claim

Code & Experiment mode hunts a leak, a bad seed, or a wrong reduction, and each finding needs a local run.

```text
/interrogate the caption of table 2 and the val numbers in paper/results.tex against configs/ and runs/. cite a log line for every number.
```

That is [`/interrogate`](../skills/interrogate/SKILL.md) in Claims & Draft mode, which audits the caption and the val numbers against the configs and the raw logs.

[Prove it works](../skills/principle-prove-it-works/SKILL.md) is the bar for done. Show the tensor, the log, or the plot.

[Lab mode](./02-lab-mode.md) is the front door back to a new goal.

[Guide](./README.md)
