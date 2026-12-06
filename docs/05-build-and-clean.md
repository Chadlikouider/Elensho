# Build and clean

In this page you build the experiment, lock a cheap test, and clean the prose. A wrong result uses [Bug fix](../skills/elensho-mode/playbooks/bug-fix.md), which traces the first bad decision under [Fix root causes](../skills/principle-fix-root-causes/SKILL.md). A prompt for that route is on [Lab mode](./02-lab-mode.md).

## Feature

Paper-grade runs every step, including [`/architect`](../skills/architect/SKILL.md) when the change crosses a function boundary. Exploratory work stays in `scratch/` and skips that step.

```text
/elensho-mode paper-grade. log an explicit seed and the commit SHA from the train script. done when a 2-step smoke run prints the seed, a finite loss, and the output path. stop before a full training job.
```

That is the [Feature](../skills/elensho-mode/playbooks/feature.md) playbook, and the smoke run is the pre-flight in [Verify](./06-verify.md).

## Prototype

```text
/elensho-mode exploratory prototype in scratch/. two reductions of the same toy batch, seed 0. done when both numbers sit next to a hand reduction.
```

That is the [Prototype](../skills/elensho-mode/playbooks/prototype.md) playbook, a throwaway comparison you later promote with [Feature](../skills/elensho-mode/playbooks/feature.md) or [Refactoring](../skills/elensho-mode/playbooks/refactoring.md).

## Refactoring

```text
/elensho-mode paper-grade. move scratch/loss.py into the training package with zero numerical change. pin a fixed-seed golden run first.
```

That is the [Refactoring](../skills/elensho-mode/playbooks/refactoring.md) playbook, which pins a fixed-seed golden run and shows the moved code still matches it within a stated tolerance.

## A failing test first

Use this when a paper-grade bug has a fast local repro. A scratch script, or a bug that needs a full training run, keeps a minimal repro.

```text
/tdd the loss matches a hand-reduced reference on a tiny batch. fixed seed. show the test failing before the fix.
```

That is [`/tdd`](../skills/tdd/SKILL.md), which writes a fast failing pytest or C++ test on a fixed seed and only then applies the smallest fix.

## A caption

```text
/technical-writing revise the caption of table 2 in paper/results.tex. state the metric, the split, the seed count, and the takeaway in one sentence. then /unslop it.
```

That runs [`/technical-writing`](../skills/technical-writing/SKILL.md) on the caption and then [`/unslop`](../skills/unslop/SKILL.md), and the caption has to match the reduction and the seed log in code.

## Stop the repeat

[Encode lessons in structure](../skills/principle-encode-lessons-in-structure/SKILL.md) is the same move when you hear yourself repeat an instruction.

```text
/correct the loader once accepted a split that put train ids in val. make the next paper-grade run fail on that.
```

That is [`/correct`](../skills/correct/SKILL.md), which turns the leak into a schema, an assertion, or a pre-flight script and proves the check fails on the old mistake.

## A skill of your own

```text
/elensho-mode write a skill for our 2-step smoke check. trigger it on paper-grade training runs.
```

That is the [Authoring a skill](../skills/elensho-mode/playbooks/authoring-a-skill.md) playbook, which validates the skill locally and commits it on its own.

Next: [Verify](./06-verify.md).

[Guide](./README.md)
