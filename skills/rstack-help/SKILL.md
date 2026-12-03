---
name: rstack-help
description: Guides users through RStack setup, /rstack-mode, and picking the skill, playbook, or principle for a research task. Type /rstack-help with a question.
disable-model-invocation: true
---

# RStack help

Answer the user's question about RStack, hand them a prompt they can send, and link the file the answer came from. For a help question, do not start the work. The user asked how, and an RStack run spends real tokens, so let them send the prompt.

A message that asks for work, such as "use rstack to debug this loss spike", is not a help question. Read [`rstack-mode`](../rstack-mode/SKILL.md) and do the work under it.

This file maps questions to the skills and references that hold the answers. Those files own the details. Read the file you route to before you quote it, and trust it when it disagrees with this map. When linking files to the user, use the public copy `https://github.com/Chadlikouider/rstack/blob/main/` followed by its path if the local plugin path is not clickable.

## Find out what they need

Infer the need from the message and the conversation. A named situation, such as "which skill audits my paper's claims?", goes straight to its section. If the need is still unclear, ask one multiple-choice question with these options, then answer only the section they pick:

- Get set up
- Start a task with `/rstack-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Adapt RStack to my lab

Check the state that changes the answer, and mention it only when it does:

- On Cursor, no `~/.cursor/rules/rstack-models.mdc` means `/setup-rstack` has not run for this user, so every role uses its default model.

When the model rule is missing on Cursor and it matters (new user, setup or cost question, or model-selection question), ask once whether they want to run `/setup-rstack` now or later.

## Get set up

1. Install RStack in your harness (see the [README](../../README.md) for Claude Code, Codex, and Cursor commands).
2. On Cursor, run [`/setup-rstack`](../setup-rstack/SKILL.md) to set your reasoning budget and per-role model map. The rule applies to new chats.
3. Start a real task with `/rstack-mode`, a goal, whether the work is exploratory or paper-grade, and a check that can pass or fail.

Installing changes nothing until you invoke a skill. Only `/setup-rstack` loads from natural language. Offer to word their first prompt with them, per [`references/prompting.md`](references/prompting.md).

If cost is the worry, explain where tokens go: RStack spends extra tokens on subagents and multi-model panels (`arena`, `interrogate`). Rerun `/setup-rstack` with a smaller budget or `inherit-parent`, shorten panel lists, and keep exploratory scratch work lightweight.

RStack supports Claude Code, Cursor, and Codex. In Claude Code, skills take the plugin prefix (such as `/rstack:rstack-mode`). Cursor-only features like Custom Modes and `/loop` degrade cleanly when run in Claude Code or Codex.

## Start a task with `/rstack-mode`

`/rstack-mode` classifies the task as exploratory or paper-grade, matches it to a playbook, copies the playbook's steps into the todo list, and invokes other skills as needed. A good prompt states the goal, the lifecycle, and how to tell it is done. Read [`references/prompting.md`](references/prompting.md) before helping word one.

On Cursor, Enter on `/rstack-mode` attaches the skill to one turn, while Option+Enter (Mac) or Alt+Enter (Windows) starts a Custom Mode that persists until exited. Mid-chat, say "new task" to match a fresh playbook. `/rstack-mode` spawns `lab-agent` for delegated playbook steps.

## Pick a skill

The default answer is `/rstack-mode`, which routes to playbooks and calls other skills when needed. Name a skill directly when the user wants a focused pass. Read the skill before recommending it, and give one example prompt.

| The user wants to | Skill |
|---|---|
| Run a research coding or analysis task with scaled rigor | [`/rstack-mode`](../rstack-mode/SKILL.md) |
| Check that the agent understood the research goal before starting | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| Rewrite a prompt deeper (rawer data, expert methods, outside check) without executing it | [`/sharpen`](../sharpen/SKILL.md) |
| Learn expert terminology across neighboring fields with verified paper/project links | [`/reframe`](../reframe/SKILL.md) |
| Understand how a codebase or baseline works, or where new code should live | [`/how`](../how/SKILL.md) |
| Trace why a codebase, hyperparameter, or experiment is shaped this way | [`/why`](../why/SKILL.md) |
| Understand a subsystem, algorithm, or diff explained plainly with progressive diagrams | [`/teach`](../teach/SKILL.md) |
| Rebuild context across recent chats, git history, and experiment logs on a topic | [`/recall`](../recall/SKILL.md) |
| Catch up on what changed in this chat since their last message, with plots and waiting decisions | [`/ketchup`](../ketchup/SKILL.md) |
| Check what a pipeline or code change could silently break downstream and prove the key safety fact | [`/blast-radius`](../blast-radius/SKILL.md) |
| Design data shapes, interfaces, and module boundaries before paper-grade implementation | [`/architect`](../architect/SKILL.md) |
| Spawn parallel competing attempts at a hard design or script and graft the best parts | [`/arena`](../arena/SKILL.md) |
| Fan out parallel checks, audits, or sweeps across slices and return one report | [`/swarm`](../swarm/SKILL.md) |
| Stress-test experiment code, experimental setup, or paper claims adversarially across models | [`/interrogate`](../interrogate/SKILL.md) |
| Lock down a subtle bug with a cheap failing regression test before fixing it | [`/tdd`](../tdd/SKILL.md) |
| Clean AI writing tells out of papers, notes, or replies | [`/unslop`](../unslop/SKILL.md) |
| Write or revise academic prose, LaTeX sections, figure captions, rebuttals, or experiment notes | [`/technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply again in plain human language | [`/bro`](../bro/SKILL.md) |
| Vet a benchmark, latency, throughput, or metric measurement before trusting or reporting it | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Design an auditable workflow for a large, multi-stage, or unattended research campaign | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| Keep an append-only experiment and decision trail (`decisions.tsv`) and audit it afterward | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| Configure per-role models and reasoning budget (Cursor) | [`/setup-rstack`](../setup-rstack/SKILL.md) |
| Mine a finished session transcript for durable skill improvements | [`/reflect`](../reflect/SKILL.md) |
| Turn repeated agent mistakes in a paper-grade repo into structural checks | [`/correct`](../correct/SKILL.md) |
| Find their way around RStack | `/rstack-help` |

Close calls:

- `/how` explains what the code does. `/why` explains the reasons from commits, configs, and logs. `/teach` runs one or both and explains the result plainly.
- `/arena` gives every worker the same brief and merges the best parts. `/swarm` partitions work into slices or runs a race and returns one consolidated report.
- `/interrogate` adversarially attacks experiment code, evaluation setups, or paper claims. `/blast-radius` traces silent downstream breakage outside a diff (caches, seeds, dtypes, shared loaders) and proves the one fact that makes a change safe.
- `/recall` rebuilds context across recent chats and local experiment records. `/ketchup` covers only this chat since the user's last message. Resuming one specific prior chat or branch is the Session pickup playbook.
- `/figure-it-out` designs a custom multi-phase run. The Autonomous run playbook drives one defined exit predicate to completion.

## Playbooks and principles

Playbooks are step lists inside `/rstack-mode`, not standalone slash commands. Describing the task inside `/rstack-mode` selects one:

- Investigation, Bug fix, Perf issue, Hillclimb, Runtime forensics, Trace forensics, Feature, Refactoring, Prototype, Authoring a skill, Autonomous run, Session pickup, Pause safely, Multi-phase plan.

Principles are 23 one-rule skills (`principle-*`) indexed inside `/rstack-mode`. Steer by name, such as "apply explain the number before claiming that speedup", or load `/principle-<name>` directly.

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| The mode stopped applying after a few turns | On Cursor, start it as a Custom Mode (Option/Alt+Enter), or prefix each new task with `/rstack-mode`. |
| A question got treated as the next step of the last task | Say "new task", or say the turn does not need the mode. |
| A new model choice had no effect | `~/.cursor/rules/rstack-models.mdc` applies to new chats. Start a new chat. |
| The agent over-engineered a throwaway script | State "exploratory, throwaway" up front, or invoke the Prototype playbook. |
| The agent launched or planned an expensive run without checking | Remind it of the pre-flight check and pause gate in `/rstack-mode` and `principle-never-block-on-the-human`. |
| A reply claims a win from a single seed or without profiling | Invoke `/benchmark-checklist` or "apply explain the number". |
| A reply claims success because the script exited 0 | Ask for the real output, loss curve, or artifact check (`principle-prove-it-works`). |

For one-line steers, see [`references/prompting.md`](references/prompting.md).

## Adapt RStack to your lab

- [`/reflect`](../reflect/SKILL.md) mines a finished session for durable edits to existing skills.
- `/rstack-mode write a skill for <workflow>` runs the Authoring a skill playbook.
- [`/correct`](../correct/SKILL.md) encodes recurring repo mistakes as assertions, schema checks, or scripts.

## Reply

Lead with the answer. Give at most one example prompt in a code block, adapted from [`references/recipes.md`](references/recipes.md) when one fits, then link the source file. Keep it short unless the user asked for the whole map.
