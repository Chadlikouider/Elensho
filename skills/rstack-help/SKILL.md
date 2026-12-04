---
name: rstack-help
description: Guides users through RStack setup, /rstack-mode, and picking the skill, playbook, or principle for a research task. Type /rstack-help with a question.
disable-model-invocation: true
---

# RStack help

Answer questions about RStack, give a ready-to-send prompt, and link the source file. Do not start the work on a help question (let the user spend tokens by sending the prompt). If the message actually asks for work ("use rstack to debug this loss spike"), read [`rstack-mode`](../rstack-mode/SKILL.md) and execute it.

Read any target file before quoting it and trust it over this map. If a local plugin link is not clickable, link `https://github.com/Chadlikouider/rstack/blob/main/<path>`.

## Route the question

Infer the topic from the message. If unclear, ask one multiple-choice question and answer only what they pick:

- Get set up
- Start a task with `/rstack-mode`
- Pick a skill for a situation
- Fix a run that went wrong
- Adapt RStack to my lab

On Cursor, if `~/.cursor/rules/rstack-models.mdc` is missing and it matters (new user, setup, cost, or model choice), note that defaults apply and ask once whether they want to run `/setup-rstack` now or later.

## Get set up

1. Install RStack per the [README](../../README.md) (Claude Code, Codex, or Cursor).
2. On Cursor, run [`/setup-rstack`](../setup-rstack/SKILL.md) to set budget and per-role models (applies to new chats).
3. Start a task with `/rstack-mode`, stating goal, lifecycle (exploratory vs paper-grade), and a pass/fail check. Offer prompt help via [`references/prompting.md`](references/prompting.md).

Only `/setup-rstack` loads from natural language; other skills load on invocation. To cut token cost, rerun `/setup-rstack` with a smaller budget or `inherit-parent`, shorten `arena`/`interrogate` panel lists, and keep scratch tasks exploratory. In Claude Code, prefix commands with `/rstack:` (e.g., `/rstack:rstack-mode`); Cursor-only features (Custom Modes, `/loop`) degrade cleanly in Claude Code and Codex.

## Start a task with `/rstack-mode`

`/rstack-mode` sets exploratory vs paper-grade rigor, picks a playbook, copies steps into the todo list, and invokes sub-skills and `lab-agent` as needed. State goal, lifecycle, and done check (see [`references/prompting.md`](references/prompting.md)). On Cursor, Enter attaches `/rstack-mode` for one turn; Option+Enter (Mac) or Alt+Enter (Windows) activates a persistent Custom Mode. Say "new task" mid-chat to match a fresh playbook.

## Pick a skill

Default to `/rstack-mode`; name a skill directly for a focused pass. Read the skill before recommending it and give one example prompt.

| The user wants to | Skill |
|---|---|
| Run a research coding or analysis task with scaled rigor | [`/rstack-mode`](../rstack-mode/SKILL.md) |
| Check the agent understood the goal before starting | [`/in-your-own-words`](../in-your-own-words/SKILL.md) |
| Rewrite a prompt deeper (rawer data, expert methods, outside check) | [`/sharpen`](../sharpen/SKILL.md) |
| Learn expert cross-field terminology with verified links | [`/reframe`](../reframe/SKILL.md) |
| Understand how code works or where new code should live | [`/how`](../how/SKILL.md) |
| Trace why code, a hyperparameter, or an experiment is shaped this way | [`/why`](../why/SKILL.md) |
| Understand a subsystem or diff plainly with progressive diagrams | [`/teach`](../teach/SKILL.md) |
| Rebuild context across recent chats, git history, and logs | [`/recall`](../recall/SKILL.md) |
| Find silent downstream breakage and prove the key safety fact | [`/blast-radius`](../blast-radius/SKILL.md) |
| Sketch data shapes, interfaces, and module boundaries before paper-grade code | [`/architect`](../architect/SKILL.md) |
| Spawn parallel competing attempts and graft the best parts | [`/arena`](../arena/SKILL.md) |
| Fan out parallel checks, audits, or sweeps and return one report | [`/swarm`](../swarm/SKILL.md) |
| Stress-test experiment code, setups, or paper claims adversarially | [`/interrogate`](../interrogate/SKILL.md) |
| Lock down a subtle bug with a cheap failing regression test | [`/tdd`](../tdd/SKILL.md) |
| Clean AI tells out of papers, notes, or replies | [`/unslop`](../unslop/SKILL.md) |
| Draft or revise academic prose, LaTeX, captions, rebuttals, or notes | [`/technical-writing`](../technical-writing/SKILL.md) |
| Hear the last reply in plain human language | [`/bro`](../bro/SKILL.md) |
| Vet a benchmark, timing, or accuracy number before reporting | [`/benchmark-checklist`](../benchmark-checklist/SKILL.md) |
| Design an auditable workflow for a large/multi-stage campaign | [`/figure-it-out`](../figure-it-out/SKILL.md) |
| Keep and audit an append-only `decisions.tsv` experiment trail | [`/show-me-your-work`](../show-me-your-work/SKILL.md) |
| Configure per-role models and reasoning budget (Cursor) | [`/setup-rstack`](../setup-rstack/SKILL.md) |
| Mine a session transcript for durable skill edits | [`/reflect`](../reflect/SKILL.md) |
| Turn repeated repo mistakes into structural checks | [`/correct`](../correct/SKILL.md) |
| Find your way around RStack | `/rstack-help` |

Close calls:

- `/how` = mechanics, `/why` = commit/log rationale, `/teach` = runs both and explains plainly.
- `/arena` = same brief to N workers, merge best parts. `/swarm` = slice coverage or race, one consolidated report.
- `/interrogate` = adversarial attack on code/setup/paper claims. `/blast-radius` = silent downstream breakage (caches, seeds, dtypes, shared loaders) + proven safety fact.
- `/recall` = recent chats + local research records. One specific prior chat/branch = `session-pickup` playbook.
- `/figure-it-out` = designs a multi-phase workflow. `autonomous-run` playbook = drives one exit predicate.

## Playbooks and principles

Playbooks live inside `/rstack-mode` (no slash commands) and are selected from the task description: Investigation, Bug fix, Perf issue, Hillclimb, Runtime forensics, Trace forensics, Feature, Refactoring, Prototype, Authoring a skill, Autonomous run, Session pickup, Pause safely, Multi-phase plan.

Principles are 14 one-rule skills (`principle-*`) indexed in `/rstack-mode`; steer by name ("apply explain the number") or invoke `/principle-<name>`.

## Fix a run that went wrong

| Symptom | Fix |
|---|---|
| Mode stopped applying after a few turns | On Cursor use Custom Mode (Option/Alt+Enter), or prefix tasks with `/rstack-mode`. |
| New question treated as continuation | Say "new task" or note the turn needs no mode. |
| New model rule had no effect | `~/.cursor/rules/rstack-models.mdc` applies only to new chats. |
| Agent over-engineered a scratch script | State "exploratory, throwaway" up front, or use Prototype. |
| Agent launched/planned a costly run unasked | Cite `/rstack-mode`'s pre-flight check and `principle-never-block-on-the-human` pause gates. |
| Single-seed win or unprofiled speedup claimed | Run `/benchmark-checklist` or "apply explain the number". |
| Success claimed from exit code 0 | Ask for real outputs, curves, or artifacts (`principle-prove-it-works`). |

More steers: [`references/prompting.md`](references/prompting.md).

## Adapt RStack to your lab

- [`/reflect`](../reflect/SKILL.md): turn session lessons into skill edits.
- `/rstack-mode write a skill for <workflow>`: runs Authoring a skill.
- [`/correct`](../correct/SKILL.md): encode recurring repo mistakes in code/checks.

## Reply

Lead with the answer, give at most one example prompt adapted from [`references/recipes.md`](references/recipes.md), and link the source file. Stay brief unless asked for the full map.
