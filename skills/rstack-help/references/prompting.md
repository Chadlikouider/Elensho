# Word the prompt

A prompt states the research goal, the lifecycle (exploratory or paper-grade), and the check for done. The playbook supplies the steps, so a few plain sentences beat a long spec.

## Put in

- The goal. Say what hypothesis you are testing, what bug you see, or what claim you need to verify.
- The lifecycle. Say "exploratory, scratch" for quick probes or "paper-grade" for code behind reported numbers.
- The done check. Make it pass or fail. "Improve accuracy" and a wall-clock duration are not checks. "Beat baseline on val across 3 seeds with test untouched" or "repro matches reference within 1e-5" are checks.
- The proof to show. Ask for the real command output, per-seed metrics with spread, profiler summary, diff of outputs, or plot path.
- What you already know. A stack trace, SLURM job ID, loss log path, commit SHA, or config path saves a search.
- Real constraints. "Repro on CPU with 2 batches first", "do not submit SLURM jobs without asking", "do not touch the eval split", and "zero numerical change" each change what the agent does.

## Leave out

- The how. State the requirement and leave the agent room to find a simpler mechanism.
- A hand-ordered list of skills. Let `/rstack-mode` pick the playbook; name a skill only to override one step.
- Your pet theory of a bug before the agent restates the symptom. A stated guess narrows debugging too early.

## Load the context first

- For a tangled bug or paper critique, ask `/in-your-own-words` before touching code.
- In a fresh chat, run `/recall` on the experiment or topic so you do not re-run dead ends.
- Before modifying an unfamiliar baseline or C++/CUDA kernel, ask `/how` for mechanics and `/why` for the commit and config history.
- Ask `/teach` to make the case for an algorithm or fix ("convince me this fixes the gradient mismatch and not just the symptom").

## Prototype before committing

- For an open modeling or algorithmic fork, ask for 2-3 cheap prototypes on a toy dataset or synthetic case before building the full pipeline.
- Settle empirical questions with a small run rather than debating them in the abstract.
- Ask for a multi-phase plan only after the core design and baseline harness are pinned.

## Follow up short

- "do it", "continue", and "keep going on local checks" work once the chat holds the task.
- Start with "new task" when switching topics so the mode picks a fresh playbook.

## Before stepping away

- Give an explicit compute cap ("local CPU/single-GPU checks only, no cluster jobs, stop before launching the 5-seed sweep").
- Write done as a checkable predicate and ask for a `decisions.tsv` log via `/show-me-your-work`.
- Name the exit condition ("if 5 hypotheses fail to beat baseline on val, stop and summarize what we ruled out").

## Steer in one line

- Restate the boundary: "exploratory only, put this in `scratch/` and do not touch the training pipeline."
- Name the principle: "apply explain the number. show the profile and 3-seed spread before calling this faster."
- Demand real verification: "apply prove it works. show the actual eval output, not just that the script exited 0."
