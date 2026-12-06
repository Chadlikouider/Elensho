# Design the change

In this page you fix the shape of the code and the experiment before a paper-grade implementation. [Build and clean](./05-build-and-clean.md) is where that shape gets written down.

## Sketch the boundary

[Feature](../skills/elensho-mode/playbooks/feature.md) runs this step for paper-grade code that crosses a function boundary.

```text
/architect the paper-grade loader and loss. name the tensor shapes, the reduction axis, and who owns the train/val split.
```

[`/architect`](../skills/architect/SKILL.md) traces what the change touches, sketches two shapes, and picks the one where each piece of state has one owner.

## Bake off a contested shape

Use this when one sketch would lock the reduction.

```text
/arena design the loss reduction for variable-length batches. every candidate uses seed 0, the same toy batch, and a hand-computed reference.
```

[`/arena`](../skills/arena/SKILL.md) gives several candidates the same brief, picks a base, and grafts in the strongest pieces of the others.

## Design the campaign

Large, cross-cutting, unattended, or unmatched work inside [`/elensho-mode`](../skills/elensho-mode/SKILL.md) routes here. [Lab mode](./02-lab-mode.md) lists the narrower routes.

```text
/figure-it-out paper-grade. plan the harness, the method, and the ablations. done when each phase has a local pre-flight and a compute gate. test split stays sealed.
```

[`/figure-it-out`](../skills/figure-it-out/SKILL.md) writes that phase list, with a pre-flight and a compute gate on each phase.

## Principles that change the design

Name the principle in the prompt (`apply exhaust the design space`) or open the skill linked below.

| Principle | It changes the design when |
| --- | --- |
| [Foundational thinking](../skills/principle-foundational-thinking/SKILL.md) | Tensor shapes and the eval harness come before the method |
| [Exhaust the design space](../skills/principle-exhaust-the-design-space/SKILL.md) | An open loss, model, or system choice has no clear precedent |
| [Redesign from first principles](../skills/principle-redesign-from-first-principles/SKILL.md) | A new requirement is going into an old pipeline |
| [Subtract before you add](../skills/principle-subtract-before-you-add/SKILL.md) | Dead branches and stale baselines are still in the file |
| [Laziness protocol](../skills/principle-laziness-protocol/SKILL.md) | The next edit would add an abstraction or a flag |
| [Attack the premise](../skills/principle-attack-the-premise/SKILL.md) | Two fixes that share a premise failed the same check |

[Build the lever](../skills/principle-build-the-lever/SKILL.md) turns repeated hand work into a script you can rerun. [Minimize reader load](../skills/principle-minimize-reader-load/SKILL.md) rejects a shape a co-author cannot trace.

```text
/elensho-mode exploratory. compare two loss reductions on one toy batch in scratch/. same seed. done when each loss is printed beside a hand-computed value.
```

That matches [Prototype](../skills/elensho-mode/playbooks/prototype.md), the two-or-three cheap variants [Exhaust the design space](../skills/principle-exhaust-the-design-space/SKILL.md) asks for before a paper-grade build.

Next: [Build and clean](./05-build-and-clean.md).

[Guide](./README.md)
