### Autonomous run

**You own the exit condition and compute guardrail.** Define done and the compute cap, then drive to it without spinning.

1. **State exit condition and compute cap before iteration 1.** Set a checkable predicate (repro passes, C++ tests green, val metric clears threshold across N seeds on frozen harness) and a strict resource cap (local CPU/single-GPU only, max wall time/iterations, no unapproved cluster jobs).
2. **Pick the wake mechanism.** On Cursor (`/loop`), watch an external event (local PID, log marker, SLURM job state) via a watcher subagent plus heartbeat fallback; otherwise run bounded local iterations.
3. **Iterate cleanly.** Make the smallest evidence-backed change, run a cheap pre-flight check before heavier runs, verify against the predicate, commit if advancing, and revert in full (including "might help" extras) if not. Check each unit before starting the next.
4. **Respect hard research pauses.** Fix cheap, reversible local blockers yourself. **Always stop and surface** before:
   - Launching a slow/expensive job outside the pre-authorized cap
   - Deleting results, checkpoints, or datasets
   - Modifying an eval protocol, split, metric, or baseline
   - Hitting a research-direction fork or genuine dead end
5. **Checkpoint every iteration via show-me-your-work.** Log every attempt (kept or reverted) in `decisions.tsv` with commit SHA, config, seed(s), and artifact path.
6. **Stop cleanly** at the predicate or compute cap. On a plateau, pivot (**attack-the-premise**) instead of spinning; surface dead ends plainly and never relax the predicate or touch held-out test to declare victory.

**Reply:** exit condition and compute cap, iterations run, landed changes with commit SHAs, reverts, `decisions.tsv` path, and final predicate state.
