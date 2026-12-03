### Trace forensics

**You own the diagnosis from the existing artifact.**

Distinct from **Runtime forensics**, which instruments a live process. Here the capture already exists (a PyTorch profiler trace, `nsys-rep` / sqlite export, CUDA memory pickle snapshot, `perf.data`, C++ core dump, or archived SLURM/training log). Read it; do not re-run an expensive job just to look at what you already captured.

1. **Identify the format and load it with the right tool.** Parse large traces, logs, or snapshots in a subagent (**principle-guard-the-context-window**) and keep the reduced finding in the main thread. Pick each subagent's reasoning level per the Subagents section.
2. **Transform the raw artifact into a queryable form.** Convert JSON/gz traces, `nsys` reports, or training logs into sqlite or a small Python analysis script (one row per kernel, op, step, rank, or allocation) before drawing conclusions (**build-the-lever**).
3. **Narrow to the cause.** Query for the kernels/ops holding wall time, GPU idle gaps (dataloader or host-sync bubbles), memory spikes and retained allocation stacks, straggler ranks, or the first step where loss/grad norms went anomalous.
4. **Attribute to source.** Map the hot kernel, op, or log event to file, symbol, and line via the trace's stack frames or source correlation. A frame without source mapping is not yet a diagnosis; resolve symbols or state plainly that the artifact lacks them.
5. **Confirm if paired.** If you have before/after captures or baseline/treatment traces, diff them directly. Otherwise mark the finding as the strongest hypothesis the artifact supports, not a confirmed root cause.
6. **Hand back a cited diagnosis.** No code edit unless asked; route to Bug fix or Perf issue once the cause is known. Throughput checkpoint stays one line: `throughput checkpoint: n/a, read-only forensics`.

**Reply:** the artifact and format, the reduced finding with numbers, the source location, any analysis script/artifact paths, and whether a paired capture confirmed it.
