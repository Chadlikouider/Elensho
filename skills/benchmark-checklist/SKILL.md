---
name: benchmark-checklist
description: "Vet a measured research number (speedup, runtime, memory, throughput, or model accuracy/loss) before trusting, reporting, or putting it in a paper table. Checks limiter, baseline parity, physical limits, silent errors, seed/run spread, CUDA sync, and provenance. Use for /benchmark-checklist or before trusting a benchmark or ablation result."
disable-model-invocation: true
---

# Benchmark checklist

Vet every measured number (speedup, C++/CUDA kernel benchmark, throughput, ablation table, or hillclimb harness) from a real run, never from reading code.

For a quick exploratory ballpark, one run suffices; still check questions 4 and 7 (including GPU sync) and label it a single exploratory run. Method comparisons and paper numbers are never ballparks.

## Before running

- Write the exact claim to test ("our fused CUDA kernel is 1.8x faster than PyTorch eager at batch size 64 in bf16 on A100" or "Method B beats Baseline A on val F1 across 5 seeds").
- Read the measurement and eval scripts end to end; note what they time, synchronize, average, filter, or ignore.
- Record provenance: commit SHA (and dirty state), exact config/flags, hardware (`nvidia-smi`, CPU, RAM), library/compiler versions (PyTorch, CUDA, GCC/Clang), and seeds.
- Check contention (`uptime`, `nvidia-smi`, SLURM node load, throttling). If you cannot isolate the node, interleave runs (A, B, A, B) and note the contention.

## The questions

1. **Why not double? (Limiter.)** Profile in an unreported run (`torch.profiler`, `nsys`/`ncu`, `py-spy`/`cProfile`, `perf`, GPU util, memory bandwidth, dataloader wait) and map the hot spot to source. For quality metrics, inspect error slices or loss terms. If a change did not move the number, the limiter explains why.
2. **Baseline parity?** Run every side equally tuned: release builds (`-O3`, `torch.compile`/eval mode as appropriate), same precision (`fp32`/`bf16`), warmup, batch/compute budget, preprocessing, split, and tuned hyperparameters. Never pick a winner against an untuned or debug-mode baseline.
3. **Within physical and mathematical limits?** Check achieved GB/s vs HBM/RAM/disk bandwidth, FLOP/s vs GPU peak, and speedup vs Amdahl's law (cutting a 10% stage yields at most ~11% end-to-end speedup). Sanity-check ML metrics against label balance, chance, and trivial heuristics. Exceeding limits means caching, leakage, skipped work, or a bug.
4. **Errors or silent degradation?** Count NaNs, Infs, OOM retries, dropped batches, truncated sequences, failed solver instances, and numerical mismatches. Check outputs against a reference tolerance, not exit code 0.
5. **Reproducible across runs and seeds?** Warm up caches, JITs, and CUDA allocators, then run at least 5 alternating timing trials (A, B, A, B) and report median + spread (IQR or min-max). For stochastic training/eval, run multiple explicit seeds and report mean/median + std or CI. A gap smaller than spread is noise.
6. **Matters end to end?** Pair any microbenchmark with the real end-to-end step/workload and report the micro target's share of total time or memory (10x on 1% saves 0.9%).
7. **Did the work actually happen?**
   - **GPU/async timing:** bracket wall timers with `torch.cuda.synchronize()`, or use `torch.cuda.Event`; otherwise Python times kernel launch overhead.
   - **Lazy/dead work:** materialize and consume results so `-O3`, lazy tensors, or uniterated generators do not optimize work away.
   - **Data integrity:** confirm the intended split, zero train/val/test leakage, and no stale cached predictions.

## Report

- Lead with the verdict: faster/better, slower/worse, within noise, or inconclusive.
- Give number with units, seed/trial count, spread, limiter, hardware, commit SHA, and config/log path (e.g., "step time 42.1 ms -> 31.4 ms, median of 9 interleaved runs, IQR 0.4 ms, A100 80GB, commit `a1b2c3d`, bound by HBM bandwidth in attention backward").
- Call the verdict **inconclusive** (naming the gap) if the limiter is unknown, a baseline was untuned, questions 4/7 were unchecked, or seed variance is missing on a close call.
- Put raw per-seed/per-run logs in a linked artifact file.

## Playbook hooks

- Vet **Perf issue**'s baseline and every post-fix measurement here.
- Vet **Hillclimb**'s measurement harness here before freezing it.
