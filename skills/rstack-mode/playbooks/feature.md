### Feature

**You own the design. Plan, review, verify; delegate implementation.**

Scale ceremony to the declared lifecycle:

- **Exploratory.** Isolate in a scratch script or branch; skip step 2 (`architect`) and abstractions, but still pin a seed, verify tensor shapes/outputs on tiny input, and guard against leakage.
- **Paper-grade.** Follow every step; runs must be reproducible from one command and log commit SHA, full config, and seed(s).

1. **Trace the subsystem.** Read existing data loaders, model/algorithm interfaces, config schemas, and eval scripts before editing.
2. **Design the shape (paper-grade).** Run **architect** when crossing a function boundary; name data/tensor shapes and module boundaries first.
3. **Write the throughput checkpoint as four todo items** (`n/a: <reason>` when inapplicable):
   - **Blocking first steps.** Data/eval harness and shared interfaces land before fan-out.
   - **Independent workstreams.** Disjoint modules, C++ extensions, or scripts parallelize; shared writes serialize.
   - **Shared mutable state.** Split output dirs, caches, and worktrees so concurrent runs cannot clobber each other; serialize only for real invariants.
   - **Smallest safe decomposition.** If one worker is best, state why.
4. **Delegate implementation** to a subagent using `feature, refactoring` (default `claude-opus-5-5-xhigh-fast`) with explicit file paths, tensor/data shapes, invariants, and success criteria. Use **arena** when multiple valid shapes exist (data pipeline, C++ kernel interface, abstraction boundary) so parallel runners compete and the cross-judge guards the pick. Keep edits surgical, update all consumers of shared primitives, and commit small checked slices.
5. **Run cheap pre-flight verification.** Exercise the path end-to-end on tiny synthetic/subsampled input (1-2 train/eval steps, C++ unit check, serialization round-trip) and inspect real outputs, shapes, gradients, and logged metadata, not just exit code 0 (**prove-it-works**). Never launch expensive/multi-hour runs without confirmation.
6. **Check commit provenance.** Keep commits small, ordered, and verifiable so future runs map cleanly to commit SHAs.
7. **Stress-test if high-stakes.** Before major paper experiments on new code, run **interrogate** for silent bugs, leakage, or baseline discrepancies.

Code-coupled work takes one owner with the checkpoint inline; parent-level fan-out is for independent artifacts (audits, competing prototypes, disjoint ablations).

**Reply:** lifecycle, what you built, design choices/tradeoffs, throughput checkpoint, pre-flight output, commit SHA(s), and any pending decisions or compute gates.
