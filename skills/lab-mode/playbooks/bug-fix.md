### Bug fix

**You own this task. Plan, review, verify; delegate investigation and the fix.**

Every kept line must trace to runtime evidence. "Might help" guards (extra clamps, silent `.nan_to_num`, broad try/except) are hypotheses or cover-ups, not fixes. Revert anything motivated by a refuted hypothesis; keep only the smallest change justified by evidence.

1. **Build the cheapest real repro first.** Reproduce locally on minimal input (tiny synthetic tensor, 2-batch CPU/single-GPU run, small C++ binary, fixed seed) before touching full training or cluster runs. Ask the user only if hardware, private data, or cluster access is unreachable. Watch for silent research bugs: wrong reduction axis, split leakage, stale cached features, unintended broadcasting, `train()`/`eval()` mismatch, RNG drift, or fp32/bf16 precision loss.
2. **Binary-search the cause.** Seed candidate hypotheses from a subsystem trace and **why** (commit/config history). Each pass, pick the split cutting the most search space, inspect real intermediate tensors/values/logs (adding targeted assertions or logging exact shapes, dtypes, checksums, gradients when unclear), and eliminate. Never guess; confirm the surviving *mechanism* with runtime evidence before step 3.
3. **Plan and implement the fix.** Run **architect** first if paper-grade and crossing a function boundary. Delegate the scoped fix to a subagent using `bug-fix` (default `claude-opus-5-5-xhigh-fast`). Check sibling codepaths for the same fault (**fix-root-causes**) and check whether cached outputs or checkpoints are invalidated (**blast-radius**).
4. **Verify on the same repro and check invariants.** Confirm the repro passes and verify numerical invariants (grad check, fixed-seed golden output, exact metric match); exit code 0 or lower loss is not a pass. Flag inconclusive checks plainly.
5. **Lock it down.** If a cheap local test path exists, land the failing regression test before the fix commit (**tdd**). Skip formal tests for throwaway exploratory scripts, and name the check that verified the fix.
6. **Commit cleanly** in small, bisectable slices (repro/test, then fix).

**Reply:** what broke, root cause, fix, commit SHA(s), whether prior results or caches are invalidated, and verbatim failing-then-passing repro output.
