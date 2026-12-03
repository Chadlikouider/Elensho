---
name: benchmark-checklist
description: "Vet a measured research number (speedup, runtime, memory, throughput, or model accuracy/loss) before trusting, reporting, or putting it in a paper table. Checks limiter, baseline parity, physical limits, silent errors, seed/run spread, CUDA sync, and provenance. Use for /benchmark-checklist or before trusting a benchmark or ablation result."
disable-model-invocation: true
---

# Benchmark checklist

Use this whenever you produce or report a measured number: a before/after speedup, a C++/CUDA kernel benchmark, a training throughput claim, an ablation table, or a hillclimb harness. Answer each question from a real run, never from reading code.

For a quick exploratory ballpark, one run is enough. Still check questions 4 and 7 (including GPU synchronization), and label it as a single exploratory run. Any comparison between methods or any number headed for a paper is never a ballpark.

## Before you run anything

- Write down the exact claim you plan to make ("our fused CUDA kernel is 1.8x faster than PyTorch eager at batch size 64 in bf16 on A100" or "Method B beats Baseline A on val F1 across 5 seeds"). The questions test that sentence.
- Read the measurement and evaluation scripts end to end. Note what they time, synchronize, average, filter, or ignore.
- Record provenance up front: git commit SHA (and dirty status), exact config/flags, hardware (`nvidia-smi`, CPU model, RAM), library/compiler versions (PyTorch, CUDA, GCC/Clang), and seeds.
- Check machine contention (`uptime`, `nvidia-smi`, shared SLURM node load, thermal throttling). If you cannot isolate the node, interleave runs (A, B, A, B) so both sides see the same noise, and record the contention.

## The questions

1. **Why not double? (Name the limiter.)** Profile in a separate run you do not report, because profilers add overhead. Use `torch.profiler`, `nsys`/`ncu` (CUDA), `py-spy`/`cProfile` (Python), or `perf` (C++), plus GPU utilization, memory bandwidth, and dataloader wait time. Map the hot spot to source. If a change did not move the number, the limiter explains why. For quality/accuracy metrics, inspect error slices or loss components to see what limits further gain.
2. **Were all sides equally tuned? (Baseline parity.)** Run every method and baseline on equal footing: release/optimized builds (`-O3`, `torch.compile`/eval mode where appropriate), same precision (`fp32`/`bf16`), same warmup iterations, same batch/compute budget, same data preprocessing and split, and tuned hyperparameters rather than broken defaults. If a baseline runs untuned or in debug mode, you compared configurations, not methods. Never pick a winner against an untuned baseline.
3. **Did it break physical or mathematical limits?** Do the back-of-the-envelope arithmetic. Compare achieved GB/s against HBM/RAM/disk bandwidth, achieved FLOP/s against GPU peak, and wall-clock speedup against Amdahl's law (removing a 10% stage yields at most ~11% end-to-end speedup). For ML metrics, sanity-check against label balance, chance performance, and trivial heuristics. A number past a physical or sanity limit measured caching, leakage, skipped work, or a bug.
4. **Did it error or silently degrade?** Count NaNs, Infs, OOM retries, dropped batches, truncated sequences, failed solver instances, and numerical mismatches. Check actual output values against a reference tolerance, not just exit code 0. Fast crashes, zeroed gradients, and skipped samples look artificially fast.
5. **Does it reproduce across runs and seeds?** For timing: warm up caches, JITs, and CUDA allocators first, then run at least 5 alternating trials (A, B, A, B) and report median and spread (IQR or min-max). For stochastic training/eval: run multiple explicit seeds and report mean/median plus standard deviation or confidence interval. A delta smaller than run-to-run or seed-to-seed spread is noise, not a win.
6. **Does it matter end to end?** Next to any microbenchmark (single kernel, single layer, synthetic tensor), measure the real end-to-end training step, inference pass, or workload, and report the micro target's share of total time or memory. A 10x faster helper that takes 1% of a step moves the paper's wall time by 0.9%.
7. **Did the work actually happen?** Confirm the measured work ran inside the timed region and on the intended data:
   - **GPU/async timing:** call `torch.cuda.synchronize()` before starting and stopping wall timers, or use CUDA events (`torch.cuda.Event`). Without synchronization, Python times kernel launch overhead, not execution.
   - **Lazy/dead work:** ensure results are materialized and consumed so C++ compilers (`-O3`), lazy tensors, or unused generators cannot optimize the work away.
   - **Data integrity:** confirm the eval ran on the intended split with zero train/val/test leakage and no stale cached predictions.

## Report

- Lead with the verdict: faster/better, slower/worse, within noise, or inconclusive.
- State the number with units, seed or trial count, spread, limiter, hardware, commit SHA, and config/log path. Example: "step time 42.1 ms -> 31.4 ms (median of 9 interleaved runs, IQR 0.4 ms, A100 80GB, commit `a1b2c3d`), now bound by HBM bandwidth in attention backward."
- Mark the verdict **inconclusive** if you cannot name the limiter, if a baseline ran untuned, if synchronization/work-done was unchecked, or if seed variance is missing on a close call. Name the exact gap.
- Keep main summaries tight and store raw per-seed/per-run logs in a linked artifact file.

## Integration with playbooks

- Vet the **Perf issue** playbook's baseline and every post-fix measurement here.
- Vet the **Hillclimb** playbook's measurement harness here before freezing it.
