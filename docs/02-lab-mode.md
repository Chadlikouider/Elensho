# Route work through `/elensho-mode`

[`/elensho-mode`](../skills/elensho-mode/SKILL.md) is the front door. You give it a goal, a lifecycle, and a check. It matches a playbook, copies that playbook's steps into the todo list, and calls other skills as those steps need them. Delegated steps go to [`lab-agent`](../agents/lab-agent.md), which reads the mode skill before it works.

On Claude Code the command is [`/elensho:elensho-mode`](../skills/elensho-mode/SKILL.md). [Set up Elensho](./01-setup.md) has the prefix.

## Common routes

| The work | The route |
| --- | --- |
| A read-only question | [Investigation](../skills/elensho-mode/playbooks/investigation.md) |
| A wrong result | [Bug fix](../skills/elensho-mode/playbooks/bug-fix.md) |
| New behavior | [Feature](../skills/elensho-mode/playbooks/feature.md) |
| Same numbers, cleaner structure | [Refactoring](../skills/elensho-mode/playbooks/refactoring.md) |
| A disposable comparison | [Prototype](../skills/elensho-mode/playbooks/prototype.md) |
| Large work, or no match | [`/figure-it-out`](../skills/figure-it-out/SKILL.md) |

The other playbooks are [Perf issue](../skills/elensho-mode/playbooks/perf-issue.md), [Hillclimb](../skills/elensho-mode/playbooks/hillclimb.md), [Runtime forensics](../skills/elensho-mode/playbooks/runtime-forensics.md), [Trace forensics](../skills/elensho-mode/playbooks/trace-forensics.md), [Authoring a skill](../skills/elensho-mode/playbooks/authoring-a-skill.md), [Autonomous run](../skills/elensho-mode/playbooks/autonomous-run.md), [Session pickup](../skills/elensho-mode/playbooks/session-pickup.md), [Pause safely](../skills/elensho-mode/playbooks/pause-safely.md), and [Multi-phase plan](../skills/elensho-mode/playbooks/multi-phase-plan.md). Every file is in the [playbook directory](../skills/elensho-mode/playbooks/).

## What goes in a prompt

Exploratory work is a scratch script you can delete. It still guards against leakage, a wrong reduction axis, and an unseeded run. Paper-grade work is code behind a reported number, figure, table, or released artifact. Every reported number traces to a commit SHA, a config, a seed, and a saved log.

- **Goal.** The bug, the hypothesis, or the claim.
- **Lifecycle.** `exploratory` or `paper-grade`.
- **Check.** A comparison, a tolerance, or a command output that can pass or fail.

Add a log path, a seed, or a constraint when you already have one. Wording notes are in [prompting.md](../skills/elensho-help/references/prompting.md). The first reply restates the goal, names the lifecycle, and names the smallest change, then continues. Share a guessed cause after that restatement matches the symptom.

```text
/elensho-mode paper-grade. val loss changes when the batch size changes. repro on two CPU batches with seed 0. done when the loss matches a hand-reduced reference within 1e-5.
```

That matches [Bug fix](../skills/elensho-mode/playbooks/bug-fix.md), which reproduces the batch-size change on two batches before any edit so a wrong reduction axis can show up in the numbers.

The playbook orders the skills. Name [`/architect`](../skills/architect/SKILL.md), [`/arena`](../skills/arena/SKILL.md), or [`/interrogate`](../skills/interrogate/SKILL.md) only when you mean to override one step.

## Follow up in one line

```text
/elensho-mode do it
continue
keep going until the check passes
```

Any of these is enough once the thread holds the goal, because the playbook already has the steps.

On Cursor, Option+Enter (Mac) or Alt+Enter (Windows) keeps [`/elensho-mode`](../skills/elensho-mode/SKILL.md) on for the chat. Enter alone attaches it to one message. Custom Modes are a Cursor feature. Claude Code and Codex take the slash command on the message where you want it.

## Switch with "new task"

```text
/elensho-mode new task. exploratory. can train ids reach the val metric? do not edit code.
```

`new task` forces a fresh match, and the read-only wording selects [Investigation](../skills/elensho-mode/playbooks/investigation.md).

Read [`elensho-mode`](../skills/elensho-mode/SKILL.md) for the routing rules and the principle index. [Understand the work](./03-understand.md) is the read-only pass. [Verify](./06-verify.md) is the pause before a GPU or SLURM job.

Next: [Understand the work](./03-understand.md).

[Guide](./README.md)
