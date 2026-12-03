### Autonomous run

**You own the exit condition and the compute guardrail. Define done and the compute cap, then drive to it without spinning.**

1. **State the exit condition and compute cap before iteration 1.** Define a checkable predicate (failing repro passes, C++ tests green, val metric clears threshold across N seeds on frozen harness) and a strict resource boundary (e.g., local CPU/single-GPU only, max wall time, max iterations, no cluster submissions without approval).
2. **Pick the wake mechanism.** Where the harness supports `/loop` (Cursor), watch an external event (a local job PID, log marker, or SLURM job state) with a watcher subagent and a heartbeat fallback; otherwise run bounded local iterations. Pick each subagent's reasoning level per the Subagents section.
3. **Iterate cleanly.** Each iteration makes the smallest change the evidence justifies, runs a cheap pre-flight check before any heavier run, verifies against the predicate, commits if it advanced, and reverts in full if it did not. Belt-and-suspenders that "might help" gets reverted. Sequence work via **sequence-verifiable-units**, checking each unit before starting the next.
4. **Respect hard research pauses.** Fix cheap, reversible local blockers (broken scripts, flaky unit checks, small local bugs) yourself without blocking. **Always stop and surface to the user** before:
   - Launching a slow/expensive compute job outside the pre-authorized cap
   - Deleting experiment results, checkpoints, or datasets
   - Modifying an evaluation protocol, split, metric, or baseline
   - Hitting a genuine research-direction choice or dead end
5. **Checkpoint every iteration via show-me-your-work.** Log a row in `decisions.tsv` for every attempt (kept or reverted), including commit SHA, config, seed(s), and artifact path.
6. **Stop cleanly.** Stop when the predicate or compute cap is met. A plateau on cheap hypotheses means pivot your approach (**attack-the-premise**), not spin endlessly. Surface a genuine dead end plainly, and never relax the predicate or touch held-out test to declare victory.

**Reply:** the exit condition and compute cap, iterations run, what landed with commit SHAs, what was reverted, `decisions.tsv` path, and final predicate state.
