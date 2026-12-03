### Refactoring

**You own the contract and numerical equivalence. The structure changes. The outputs do not.** Distinct from Feature (adds new method or capability) and Bug fix (changes wrong behavior). Common in research when promoting messy exploratory scripts into paper-grade code.

If cleanup uncovers a real bug or missing feature, stop and split it out: finish the behavior-preserving refactor against the pinned outputs first, then fix the bug in its own commit so you can separate refactor noise from real metric changes. Large or cross-cutting rewrites belong to **figure-it-out**.

1. **Pin the numerical and behavioral contract first.** Trace the affected code, then record a deterministic fixed-seed golden run (exact loss curve, eval metrics, saved tensors/checksums, or C++ test outputs) before moving any code. If RNG call order will change, also pin component-level equivalence (per-layer forward/backward outputs on fixed inputs). Type checks and "it runs" are not a pin.
2. **Name the structure the code is missing** per **principle-model-the-domain**. Keep boring code when it is already clear and local. The reshape must eliminate duplicated logic, scattered config branches, or hidden global state, not add indirection.
3. **Name the target shape.** State what module boundaries, data/tensor shapes, and config flow should look like if written cleanly today (**foundational-thinking**, **redesign-from-first-principles**). If it crosses a function boundary, run **architect** before moving code.
4. **Subtract before you add.** Delete dead experiment branches, unused CLI flags, stale copies of old baselines, and one-caller wrappers before introducing the new shape (**subtract-before-you-add**). Keep the smallest diff that reaches the target (**laziness-protocol**). Revert speculative cleanups.
5. **Move in small behavior-preserving steps**, keeping the golden pin green at each step. When reshaping an internal API or config key, migrate every caller and script and delete the old path in the same wave (**migrate-callers-then-delete-legacy-apis**). No compatibility shims or dual old/new eval paths that can silently diverge. Spot-check renames across configs, shell/SLURM scripts, and LaTeX/plotting scripts, not just source code. Delegate mechanical edits to a subagent using your configured `feature, refactoring` model (default `claude-opus-5-5-xhigh-fast`) with a tight scope.
6. **Prove equivalence on the real artifact** (**prove-it-works**). Re-run the step 1 golden check and diff old vs new outputs. State whether equivalence is bitwise identical or within an explicit numerical tolerance, and explain any non-zero delta.
7. **Confirm reduced reader load** (**minimize-reader-load**). If a co-author cannot trace where a tensor, config value, or metric comes from faster than before, revert the abstraction.
8. **Commit in verifiable slices.** Subtraction commit, then structural move, then follow-on cleanup (**sequence-verifiable-units**), each keeping the equivalence pin green.

**Reply:** what structure changed, the golden pin and seed used, equivalence proof and tolerance, reader-load delta, commit SHA(s), and anything reverted. No behavior change.
