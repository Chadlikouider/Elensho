### Perf issue

**You own the measurement story and numerical equivalence.** Tie every optimization to a profile and verify outputs still match; never optimize from reading source alone.

1. **Capture a vetted baseline profile.** Run a representative fixed-seed workload past warmup/compilation noise and profile it (`torch.profiler`, `nsys`/`ncu` for CUDA, `py-spy`/`cProfile` for Python, `perf` for C++). Save both speed/memory and a reference numerical output (loss, logits, checksum). Vet the baseline and every later number with **benchmark-checklist**.
2. **Name the limiter.** Determine whether the run is compute-, memory-bandwidth-, H2D/dataloader-, sync- (`cudaStreamSynchronize`/`.item()`), or Python-overhead-bound; never claim a ceiling unmeasured. Apply the performance mantras cheapest-first, stopping once the target is met:
   1. Don't do it. Drop redundant work, unused logging, or repeated host-device syncs.
   2. Do it, but don't do it again. Cache invariant preprocessing, precompute static masks/indices.
   3. Do it less. Reduce Python loop frequency, fuse small kernels/ops, lower sync cadence.
   4. Do it later. Defer non-blocking I/O, logging, or checkpoint writes off the hot step.
   5. Do it when they're not looking. Overlap data loading, prefetching, or async H2D transfers.
   6. Do it concurrently. Batch, vectorize, parallelize workers, or saturate SIMD/GPU occupancy.
   7. Do it cheaper. Move hot loops to C++/CUDA/Triton, tighten layouts/dtypes, or improve algorithmic complexity.
3. **Implement one change at a time.** Run **architect** first if paper-grade and crossing a function boundary. Delegate implementation to a subagent using `perf-issue` (default `claude-opus-5-5-xhigh-fast`), review the diff, and verify before starting the next change.
4. **Verify speed and numerical equivalence.** Re-run the same benchmark harness (alternating before/after when possible, matching warmup and CUDA sync) and compare against step 1's reference, stating tolerance (`rtol`/`atol` or bitwise identity) explicitly. A speedup that changes gradients, loss scaling, or precision semantics is a bug.
5. **Record provenance.** Commit with before/after numbers, run count, hardware, limiter, and equivalence tolerance in the commit message or notes.

For sustained metric iteration rather than a one-off bottleneck fix, use `playbooks/hillclimb.md`.

**Reply:** hardware and workload, baseline vs post-fix with spread and run count, limiter before/after, equivalence check, commit SHA, and profile path.
