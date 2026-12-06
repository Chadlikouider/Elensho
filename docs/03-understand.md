# Understand the work

In this page you read the code, the record, and your own prompt before anyone edits.

## How it runs

```text
/how where is the val loss reduced, and which axis does that reduction use?
```

[`/how`](../skills/how/SKILL.md) walks the code and returns a mental model of the flow.

## Why it is this way

```text
/why was the train and val split written this way? cite the commit and any decision log.
```

[`/why`](../skills/why/SKILL.md) answers from git history, config diffs, `decisions.tsv`, run logs, and lab notes, and marks its own inference as inference.

## Teach it

```text
/teach me this eval loader. show how a train id could land in the val metric.
```

[`/teach`](../skills/teach/SKILL.md) runs how and why, then explains the loader in plain language, adding one diagram piece at a time when several parts move.

## Pick the thread back up

Recent work across chats is [`/recall`](../skills/recall/SKILL.md). One named branch or chat is the [Session pickup](../skills/elensho-mode/playbooks/session-pickup.md) playbook.

```text
/recall the split-leakage notes from the last two weeks.
```

[`/recall`](../skills/recall/SKILL.md) rebuilds a short brief from recent chats, git, decision logs, run logs, and drafts.

## Shape the prompt

```text
/in-your-own-words the review says our gain is train ids leaking into val.
```

[`/in-your-own-words`](../skills/in-your-own-words/SKILL.md) restates the goal and the problem so you can correct a misreading before [lab mode](./02-lab-mode.md) starts.

```text
/sharpen write the val-table caption. it should carry the split and the seed count.
```

[`/sharpen`](../skills/sharpen/SKILL.md) names the rawer material, the method, and the outside check a stronger task would use, then rewrites the prompt and leaves the caption unwritten.

```text
/reframe the loss moves when the batch size changes, and the same toy batch is quiet under another reduction.
```

[`/reframe`](../skills/reframe/SKILL.md) teaches 8 to 12 ranked terms with links it has opened, borrows words from neighboring fields, and rewrites your description.

Send a rewrite with [`/elensho-mode`](../skills/elensho-mode/SKILL.md) when the wording is right. [Design the change](./04-design.md) is the next step when the question is the shape of the code.

Next: [Design the change](./04-design.md).

[Guide](./README.md)
