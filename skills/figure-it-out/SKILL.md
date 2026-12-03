---
name: figure-it-out
description: "Design an auditable, hypothesis-driven workflow when no narrower playbook fits: a large paper-experiment campaign, a cross-cutting pipeline rewrite, or multi-stage work you review after stepping away. Scales rigor to exploratory vs paper-grade lifecycle, logs decisions, and gates expensive compute. Use for /figure-it-out or 'figure it out'."
disable-model-invocation: true
---

# Figure it out

When a research task matches no single playbook, design the workflow first. Before writing code or launching runs, define a sequence of phases that scales rigor to the lifecycle, runs the scientific method, respects compute and protocol gates, and leaves a decision trail you can audit afterward.

## Start

Open a todolist whose first item is to read the Principles section of **rstack-mode**. Then add the phases below as todos.

## Phase A: Frame

Ground in the codebase, configs, and existing logs first. Do not start executing until you can state:

- **Lifecycle:** exploratory (disposable) or paper-grade (reproducible, provenance-tracked).
- **Definition of done:** a falsifiable predicate (**prove-it-works**), including exact metrics, equivalence tolerances, or artifacts required.
- **Scope and compute budget:** rough units of work, which steps are cheap local checks vs expensive cluster/GPU runs, and any blockers grounding surfaced.
- **Rigor level:** high for paper-grade evaluation, shared data/splits, and one-way doors; light for disposable probes. Rigor means structural checks and saved artifacts, not "try harder".

Present the framing, compute hotspots, and tradeoffs before committing to a long or expensive run. Cheap reversible local work proceeds (**never-block-on-the-human**), while expensive compute jobs, artifact deletions, and evaluation-protocol changes pause for explicit user confirmation.

## Phase B: Design the workflow

Decompose into small, verifiable phases. Sequence riskiest unknowns first. Evaluation harnesses, split integrity, and baselines come before method iterations (**foundational-thinking**).

- Build and vet the evaluation/verification harness before changing the method, capturing baseline numbers and spread first so every result reads as baseline vs treatment under identical conditions.
- For major architectural or interface choices in paper-grade code, run **architect** (or **arena** if contested). Skip it for scratch probes or mechanical work (**laziness-protocol**).
- Decide what fans out. Parallelize only across disjoint seams (independent ablations, separate modules, competing prototypes), giving each worker its own worktree and output directory (**separate-before-serializing-shared-state**). Pick each subagent's reasoning level per the Subagents section of **rstack-mode**.
- Write the phase list down with explicit pre-flight checks and compute-confirmation gates.

Add the concrete phases to your todolist between Phase C and Phase D, executing each under Phase C discipline and logging each phase in Phase D as it lands.

## Phase C: Run the loop

Each unit is an experiment. State the hypothesis, make the smallest change, run a cheap pre-flight check, measure on the frozen harness, commit if it advanced, and revert in full if it did not. Verify each unit before starting the next (**sequence-verifiable-units**).

- Inspect actual outputs, logs, tensors, and plots directly, never trust a summary or exit code 0. When a result looks too good to be true, suspect leakage, a metric bug, or an observation error first (**explain-the-number**).
- Pair delegated work with an independent check or cross-model review when stakes are high. Never weaken a check or touch held-out test to force a pass.
- Record every verdict as `VERIFIED`, `NOT VERIFIED`, or `INCONCLUSIVE`. Never hide negative results.

## Phase D: Keep the audit trail

Log the run via **show-me-your-work** (`decisions.tsv`), recording commit SHA, config, seed(s), and artifact path for each step. For paper-grade campaigns, keep the trail so co-authors or your advisor can trace every reported number back to its run.

## Phase E: Verify and hand back

Check the final state against the Phase A predicate on the real artifacts, confirm provenance is complete, and encode any recurring mistake into an assertion, schema check, or pre-flight script (**encode-lessons-in-structure**).

**Reply:** the workflow designed, lifecycle and rigor level, `decisions.tsv` path, what is verified against the predicate (with commit SHAs and artifact paths), and any gated runs or open questions waiting on the user.
