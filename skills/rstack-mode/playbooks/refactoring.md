### Refactoring

**You own the contract and numerical equivalence. Structure changes; outputs do not.** Distinct from Feature (new capability) and Bug fix (wrong behavior); common when promoting exploratory scripts to paper-grade code.

If cleanup reveals a bug or missing feature, split it out: finish the behavior-preserving refactor against pinned outputs first, then fix the bug in its own commit so refactor noise stays separate from metric changes. Large cross-cutting rewrites go to **figure-it-out**.

1. **Pin the contract first.** Trace affected code and record a fixed-seed golden run (loss curve, eval metrics, saved tensors/checksums, or C++ test outputs) before moving code. If RNG call order will change, pin component-level equivalence (per-layer forward/backward on fixed inputs). Type checks and "it runs" are not a pin.
2. **Name the missing structure.** Keep clear, local boring code as-is. Reshape only to remove duplicated logic, scattered config branches, or hidden global state, not to add indirection.
3. **Name the target shape.** State module boundaries, data/tensor shapes, and config flow if written cleanly today (**foundational-thinking**, **redesign-from-first-principles**). Run **architect** before moving code across function boundaries.
4. **Subtract before adding.** Delete dead experiment branches, unused CLI flags, stale baseline copies, and one-caller wrappers first (**subtract-before-you-add**). Keep the smallest diff reaching the target (**laziness-protocol**); revert speculative cleanups.
5. **Move in small behavior-preserving steps**, keeping the golden pin green at every step. Update all callers/scripts and delete old paths in the same change (no compatibility shims or dual eval paths that silently diverge). Check renames across configs, shell/SLURM scripts, and LaTeX/plotting scripts. Delegate scoped mechanical edits to a subagent using `feature, refactoring` (default `claude-opus-5-5-xhigh-fast`).
6. **Prove equivalence on real artifacts** (**prove-it-works**). Re-run step 1's golden check, diff old vs new outputs, state bitwise identity or exact numerical tolerance, and explain any non-zero delta.
7. **Confirm lower reader load** (**minimize-reader-load**). If a co-author cannot trace a tensor, config value, or metric faster than before, revert the abstraction.
8. **Commit in verifiable slices** (subtraction, structural move, cleanup), each keeping the pin green.

**Reply:** structural changes, golden pin and seed, equivalence proof and tolerance, reader-load delta, commit SHA(s), and anything reverted. No behavior change.
