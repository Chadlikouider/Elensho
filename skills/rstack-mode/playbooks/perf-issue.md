### Perf issue

**You own the measurement story and numerical equivalence. Plan, review, verify the numbers.** Tie every optimization to a profile and confirm outputs still match. Never optimize from reading source alone.

1. **Capture a vetted baseline profile.** Run a representative, fixed-seed workload (avoiding cold-start compilation or first-batch allocation noise) and capture a real profile (`torch.profiler`, `nsys`/`ncu` for CUDA, `py-spy`/`cProfile` for Python, `perf` for C++). Record both speed/memory and a reference numerical output (loss, logits, checksum) so later steps prove equivalence. Vet the baseline, and every later number, with **benchmark-checklist**.
2. **Trace the code to name the limiter.** Identify whether the run is compute-bound, memory-bandwidth-bound, host-to-device/dataloader-bound, sync-bound (`cudaStreamSynchronize` / `.item()` stalls), or Python-overhead-bound. Do not claim a ceiling without measuring. Try the performance mantras in order, cheapest first:
   1. Don't do it. Drop redundant work, unused logging, or repeated host-device syncs.
   2. Do it, but don't do it again. Cache invariant preprocessing, precompute static masks/indices.
   3. Do it less. Reduce Python loop frequency, fuse small kernels/ops, lower sync cadence.
   4. Do it later. Defer non-blocking I/O, logging, or checkpoint writes off the hot step.
   5. Do it when they're not looking. Overlap data loading, prefetching, or async H2D transfers.
   6. Do it concurrently. Batch, vectorize, parallelize workers, or saturate SIMD/GPU occupancy.
   7. Do it cheaper. Move hot loops to C++/CUDA/Triton, tighten data layouts/dtypes, or improve algorithmic complexity.

   When an earlier mantra meets the target, stop.
3. **Plan and implement one change at a time.** If the change crosses a function boundary in paper-grade code, run **architect** first. Delegate implementation to a subagent using your configured `perf-issue` model (default `claude-opus-5-5-xhigh-fast`). Pick each subagent's reasoning level per the Subagents section. Review the diff. Verify each attempt before trying the next (**sequence-verifiable-units**).
4. **Verify both speed and numerical equivalence.** Re-run the exact benchmark harness (alternating before/after where possible, matching warmup and CUDA synchronization) and compare outputs against the step 1 reference. State the tolerance (`rtol`/`atol` or bitwise identity) explicitly. A speedup that silently changes gradients, loss scaling, or precision semantics is a bug, not a win.
5. **Record provenance.** Commit the verified change with the before/after numbers, run count, hardware, limiter, and equivalence tolerance in the commit message or notes.

For sustained iterative improvement against a metric rather than a one-off bottleneck fix, use `playbooks/hillclimb.md`.

**Reply:** hardware and workload, baseline vs post-fix number with spread and run count, limiter before/after, numerical equivalence check, commit SHA, and profile artifact path.
