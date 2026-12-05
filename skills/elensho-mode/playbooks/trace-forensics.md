### Trace forensics

**You own the diagnosis from an existing artifact.**

Unlike **Runtime forensics** (live instrumentation), the capture already exists (`torch.profiler` trace, `nsys-rep`/sqlite export, CUDA memory pickle snapshot, `perf.data`, C++ core dump, or archived SLURM/training log). Read it instead of re-running an expensive job.

1. **Identify format and offload parsing.** Parse large traces/logs/snapshots in a subagent (**principle-guard-the-context-window**) and keep reduced findings in the main thread.
2. **Make the artifact queryable.** Convert JSON/gz traces, `nsys` reports, or logs into sqlite or a small Python analysis script (one row per kernel, op, step, rank, or allocation) before concluding (**build-the-lever**).
3. **Narrow to the cause.** Query for wall-time-dominant kernels/ops, GPU idle gaps (dataloader/host-sync bubbles), memory spikes and retained allocation stacks, straggler ranks, or the first anomalous loss/grad step.
4. **Attribute to source.** Map hot kernels/ops/events to file, symbol, and line via stack frames or source correlation. Unmapped frames are not a diagnosis; resolve symbols or state they are missing.
5. **Confirm if paired.** Diff before/after or baseline/treatment traces when available; otherwise mark the finding as the strongest supported hypothesis, not a confirmed root cause.
6. **Hand back a cited diagnosis.** No code edits unless asked (route fixes to Bug fix or Perf issue). Throughput checkpoint: `throughput checkpoint: n/a, read-only forensics`.

**Reply:** artifact and format, reduced finding with numbers, source location, analysis script/artifact paths, and whether a paired capture confirmed it.
