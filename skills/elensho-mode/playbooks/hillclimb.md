### Hillclimb

**You own the metric and experimental integrity. Supervise and review; delegate attempts.** For iterative improvement of one measurable metric (val loss, accuracy, throughput, solver runtime, memory) against a target. One-off fixes use Bug fix or Perf issue.

Discipline: one hypothesis, one measurement, keep or revert. Never stack untested changes, never tune on held-out test, and never claim a win from one seed or code inspection (**prove-it-works**, **explain-the-number**).

1. **Freeze protocol and split boundary.** Trace the pipeline, name result-moving dimensions (split, model size, batch size, precision, seed, hardware), and separate **tuning/validation** (loop sees), **held-out test** (sealed until stopping), and **baseline** (same budget/protocol). Fix one metric, better direction, noise floor (spread across seeds/repeats), and a checkable stop predicate (target + minimum attempts + compute cap). Pause for confirmation before changing protocol, metric, or split.
2. **Build, vet, and freeze the harness** (**build-the-lever**). One command emits the metric, error/NaN counts, work-done counts, commit SHA, config hash, and seed(s). Vet with **benchmark-checklist** before freezing, prove sensitivity on contrasting cases (known weak config vs baseline), and record baseline multi-seed mean/median, spread, and green correctness checks.
3. **Open `decisions.tsv` via show-me-your-work** (gitignored by default, committed if needed for provenance). Log one row per attempt (kept or reverted, so nothing is cherry-picked): commit SHA, hypothesis, exact change/config, seed(s), before/after with spread, correctness checks, verdict, artifact path. Read it before each attempt.
4. **Ground each hypothesis in mechanism** (specific cause, e.g. "reduce H2D copy stalls" or "fix microbatch grad-accum scaling", not "tweak hyperparams"). For compute/throughput, follow `playbooks/perf-issue.md` step 2.
5. **Loop, one hypothesis per iteration:**
   - Delegate the scoped change to a subagent using the `hillclimb` model (default `claude-opus-5-5-xhigh-fast`), supervising and reviewing diffs (**guard-the-context-window**). Fan out independent hypotheses in parallel, each in its own worktree and output dir.
   - Run a cheap pre-flight smoke check (tiny batch, 1-2 steps, NaN/shape/output sanity) before costly runs. Pause before slow/expensive jobs unless pre-authorized within the compute cap.
   - Measure before/after on the frozen val harness across enough seeds/repeats to clear the noise floor, plus correctness checks.
   - Keep only if the gain clears spread and correctness stays green; otherwise revert in full (never leave "might help" tweaks).
   - Commit each kept change cleanly (`git add <files>`, never `-A`), and log every attempt in `decisions.tsv`.
   Finish checking one iteration before starting the next. For unattended runs within a pre-authorized cap, borrow only the wake mechanism from `playbooks/autonomous-run.md`.
6. **Break plateaus.** After consecutive rejects, stop turning the same knob: write down the shared assumption (**attack-the-premise**), profile or inspect failure cases, re-read data/logs, or try a structural change. Correctness, fairness, and simplicity outrank the number; revert wins that add leakage/unfairness, keep simplifications that hold the number (**laziness-protocol**).
7. **Evaluate held-out test once, only when stopping.** Pause before unlocking held-out test or launching final multi-seed runs. Never resume tuning after inspecting test without disclosing it.
8. **Stop cleanly** at the stop predicate, compute cap, or noise floor. Never relax the predicate or drop negative attempts.

**Reply:** metric/protocol/target, baseline-to-final with spread and seed/run count, iterations (kept vs reverted), accepted changes with commit SHAs, `decisions.tsv` path, whether held-out test was touched, and best untried idea.
