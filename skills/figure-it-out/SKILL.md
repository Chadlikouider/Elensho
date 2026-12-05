---
name: figure-it-out
description: "Design an auditable, hypothesis-driven workflow when no narrower playbook fits: a large paper-experiment campaign, a cross-cutting pipeline rewrite, or multi-stage work you review after stepping away. Scales rigor to exploratory vs paper-grade lifecycle, logs decisions, and gates expensive compute. Use for /figure-it-out or 'figure it out'."
disable-model-invocation: true
---

# Figure it out

When no single playbook fits, design an auditable, hypothesis-driven workflow first that scales rigor to the lifecycle and respects compute and protocol gates.

## Start

Open a todolist whose first item is reading **elensho-mode**'s Principles section, then add Phases A-E below.

## Phase A: Frame

Ground in the codebase, configs, and logs before starting. State:

- **Lifecycle:** exploratory (disposable) or paper-grade (reproducible, provenance-tracked).
- **Definition of done:** falsifiable predicate (**prove-it-works**) with exact metrics, tolerances, or artifacts.
- **Scope & compute budget:** rough units, cheap local checks vs expensive cluster/GPU runs, and discovered blockers.
- **Rigor level:** high for paper-grade eval, shared data/splits, and one-way doors; light for disposable probes. Rigor is checks and artifacts, not "try harder".

Present framing, compute hotspots, and tradeoffs before long/expensive runs. Cheap reversible local work proceeds (**never-block-on-the-human**); expensive compute jobs, artifact deletions, and eval-protocol changes pause for confirmation.

## Phase B: Design the workflow

Decompose into small verifiable phases, riskiest unknowns first. Eval harnesses, split integrity, and baselines come before method iterations (**foundational-thinking**).

- Build, vet, and run baseline measurements (with spread) on the harness before changing the method.
- Use **architect** (or **arena** if contested) for major paper-grade interfaces; skip for scratch probes or mechanical work (**laziness-protocol**).
- Parallelize only across disjoint seams (independent ablations, separate modules, competing prototypes), giving each worker its own worktree and output directory. Set subagent reasoning levels per **elensho-mode**'s Subagents section.
- Write out the phase list with pre-flight checks and compute-confirmation gates, then insert concrete phases into your todolist between Phases C and D.

## Phase C: Run the loop

Treat each unit as an experiment: state hypothesis, make the smallest change, run a cheap pre-flight check, measure on the frozen harness, commit if it advanced, else revert in full. Verify each unit before the next.

- Inspect real outputs, logs, tensors, and plots directly; never trust summaries or exit code 0. Suspect leakage, metric bugs, or observation error when results look too good (**explain-the-number**).
- Pair high-stakes delegated work with an independent check or cross-model review. Never weaken checks or touch held-out test to force a pass.
- Record verdicts as `VERIFIED`, `NOT VERIFIED`, or `INCONCLUSIVE`. Never hide negatives.

## Phase D: Audit trail

Log each step as it lands via **show-me-your-work** (`decisions.tsv`) with commit SHA, config, seed(s), and artifact path. Keep the trail for paper-grade campaigns.

## Phase E: Verify and hand back

Check final artifacts against Phase A's predicate, verify complete provenance, and encode recurring mistakes into assertions, schemas, or pre-flight scripts (**encode-lessons-in-structure**).

**Reply:** designed workflow, lifecycle and rigor level, `decisions.tsv` path, verified results (commit SHAs + artifact paths), and any gated runs or open questions.
