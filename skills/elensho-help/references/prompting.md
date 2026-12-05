# Word the prompt

State the goal, lifecycle (exploratory vs paper-grade), and pass/fail done check. Let the playbook supply the steps.

## Include

- **Goal:** hypothesis to test, bug seen, or claim to verify.
- **Lifecycle:** "exploratory, scratch" (disposable) or "paper-grade" (reproducible, provenance-tracked).
- **Done check:** pass/fail ("beat baseline on val across 3 seeds with test untouched", "matches reference within 1e-5"), never "improve accuracy" or a duration.
- **Proof:** real command output, per-seed spread, profiler summary, output diff, or plot path.
- **Known facts:** stack trace, SLURM job ID, log/config path, commit SHA.
- **Constraints:** "repro on CPU with 2 batches first", "do not submit SLURM jobs without asking", "do not touch eval split", "zero numerical change".

## Omit

- Implementation mechanics ("the how"); leave room for a simpler fix.
- Hand-ordered skill lists (name a skill only to override a step).
- Your pet theory before the agent restates the symptom.

## Context and prototyping

- Tangled bug or critique -> `/in-your-own-words` first. Fresh chat -> `/recall`. Unfamiliar baseline/kernel -> `/how` + `/why`. Case for a fix -> `/teach`.
- Open modeling/algorithmic fork -> ask for 2-3 cheap toy prototypes first; ask for a multi-phase plan only after design and baseline harness are pinned.

## Follow-ups, stepping away, and one-line steers

- Short follow-ups ("do it", "continue") work in-thread; start with "new task" to switch topics.
- Before stepping away: set a compute cap ("local CPU/single-GPU only, stop before 5-seed sweep"), a checkable predicate, a `decisions.tsv` log (`/show-me-your-work`), and a stop condition ("stop after 5 failed hypotheses and summarize").
- Steers: "exploratory only, put this in `scratch/`"; "apply explain the number: show profile and 3-seed spread"; "apply prove it works: show real eval output, not exit code 0."
