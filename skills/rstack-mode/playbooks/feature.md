### Feature

**You own the design. Plan, review, verify.** Delegate implementation. Stay in the lead.

Scale ceremony to the code lifecycle declared at the start:

- **Exploratory.** Keep it isolated in a scratch script or branch. Skip step 2 (`architect`) and heavy abstractions. Still pin a seed, verify tensor shapes and outputs on a tiny input, and guard against leakage.
- **Paper-grade.** Follow every step below. Every run must be reproducible from one command and record commit SHA, full config, and seed(s).

1. **Trace the affected subsystem.** Read the existing data loaders, model/algorithm interfaces, config schemas, and evaluation scripts before changing anything.
2. **Design the shape (paper-grade).** Run **architect** for changes crossing a function boundary. Name the data/tensor shapes and organizing structure per **principle-model-the-domain** (typed config, registry, clean boundary over scattered boolean flags).
3. **Write the throughput checkpoint as four todo items.** A dimension that does not apply keeps its item with `n/a: <reason>`:
   - **Blocking first steps.** Data/eval harness and shared interfaces land before fan-out.
   - **Independent workstreams.** Disjoint modules, C++ extensions, or experiment scripts parallelize. Shared writes serialize.
   - **Shared mutable state.** Split output dirs, caches, and worktrees (**separate-before-serializing-shared-state**). Serialize only for real invariants.
   - **Smallest safe decomposition.** If one worker is best, name why.
4. **Delegate implementation.** Hand code-writing to a subagent using your configured `feature, refactoring` model (default `claude-opus-5-5-xhigh-fast`) with a specific scope (file paths, named data/tensor shapes, invariants, and success criteria). Pick each subagent's reasoning level per the Subagents section. When the design admits multiple valid shapes (data pipeline layout, C++ kernel interface, abstraction boundary), use **arena** so parallel runners surface alternatives and the cross-judge guards the pick. Keep edits surgical, port shared-primitive improvements to all consumers, and commit small checked slices.
5. **Run a cheap pre-flight verification.** Exercise the real path end-to-end on a tiny synthetic or subsampled input (1-2 train/eval steps, compiled C++ unit check, artifact serialization round-trip). Inspect actual outputs, shapes, gradients, and logged metadata, not just exit code 0 (**prove-it-works**). Never launch an expensive or multi-hour run without user confirmation.
6. **Check commit sequence and provenance.** Keep commits small, ordered, and verifiable (**sequence-verifiable-units**), so any future experiment run maps cleanly to a commit SHA.
7. **Stress-test if contested or high-stakes.** Before launching major paper experiments on new code, run **interrogate** to hunt for silent bugs, leakage, or unfair baseline discrepancies.

Code-coupled work goes to a single owner with the checkpoint inline. Parent-level fan-out is for slices producing independent artifacts (audits, competing prototypes, disjoint ablations).

**Reply:** lifecycle (exploratory vs paper-grade), what you built, design choices and tradeoffs, the throughput checkpoint, pre-flight verification output, commit SHA(s), and any open decisions or compute runs waiting for confirmation.
