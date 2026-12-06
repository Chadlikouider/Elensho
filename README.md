<div align="center" style="text-align: center;">
  <img src="assets/logo.png" alt="Elensho" width="420" style="display: inline-block; position: relative; left: 28px;">
</div>

# Elensho

> Go deep to go fast.

Agents write code faster than anyone can review it. Most of that code runs. Some of it is wrong in ways that never crash, like a loss averaged over the wrong axis, an eval reading from the training split, or an unsynchronized GPU timer. In research, a bug like that changes your results.

**Elensho** is a research-focused fork of [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan (`poteto`). It adapts agent workflows for CS PhD and empirical systems/ML research (Python, PyTorch, C++, SLURM/GPU clusters, and LaTeX) where the deliverable is an evidence-backed claim, not a shipped product feature.

The guide is [`docs/README.md`](docs/README.md).

## How Elensho works

- **Two code lifecycles.** Exploratory code (`scratch/`, toy benchmarks, quick probes) stays cheap and disposable. Paper-grade code requires single-command reproducibility, explicit seeds and variance, honest baseline parity, and numbers traceable to a commit SHA, exact config, and raw run log.
- **Cheap checks before expensive runs.** Run a local 1-2 batch sanity check before launching multi-hour GPU or SLURM jobs.
- **Hard pause gates.** Agents proceed on cheap, reversible local edits, and pause for confirmation before launching expensive compute jobs, deleting results or checkpoints, changing evaluation protocols or splits, or touching a sealed test set.
- **Academic writing.** Prose guidance targets LaTeX papers, self-contained figure and table captions, rebuttals, talks, and experiment notes.

## Install

Works with **Claude Code**, **Cursor**, and **Codex**.

```bash
# Claude Code
/plugin marketplace add Chadlikouider/elensho
/plugin install elensho@elensho

# Codex (then install elensho from /plugins)
codex plugin marketplace add Chadlikouider/elensho

# Cursor (then run "Developer: Reload Window")
git clone https://github.com/Chadlikouider/elensho ~/.cursor/plugins/local/elensho
```

On Cursor, run `/setup-elensho` once to configure per-role models and your reasoning budget in `~/.cursor/rules/elensho-models.mdc`.

## What is inside

- **Entry mode:** `/elensho-mode` (routes delegated steps to `agents/lab-agent.md`), `/elensho-help`, and `/setup-elensho`.
- **14 Playbooks** (`skills/elensho-mode/playbooks/`): `investigation`, `bug-fix`, `perf-issue`, `hillclimb`, `runtime-forensics`, `trace-forensics`, `feature`, `refactoring`, `prototype`, `authoring-a-skill`, `autonomous-run`, `session-pickup`, `pause-safely`, `multi-phase-plan`.
- **21 Workflow & Utility Skills:** `architect`, `arena`, `benchmark-checklist`, `blast-radius`, `bro`, `correct`, `figure-it-out`, `how`, `in-your-own-words`, `interrogate`, `recall`, `reflect`, `reframe`, `sharpen`, `show-me-your-work`, `swarm`, `tdd`, `teach`, `technical-writing`, `unslop`, `why`.
- **14 Principles** (`skills/principle-*/`): core design, verification, delegation, and meta principles indexed directly inside `/elensho-mode`.

See [`CHANGES.md`](./CHANGES.md) for the full file-by-file record of what was kept, rewritten, renamed, or deleted from upstream `pstack`.

## License & attribution

MIT License. See [`LICENSE`](./LICENSE). Elensho is derived from `pstack` by Lauren Tan (`poteto`).
