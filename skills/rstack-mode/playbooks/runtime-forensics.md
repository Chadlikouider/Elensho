### Runtime forensics

**You own the diagnosis. Instrument the live process or job, do not theorize from source.** The deliverable is a cited diagnosis, not a fix.

1. **Capture the live signal.** Attach or instrument the running process or local minimal repro: `py-spy dump` / `py-spy record` or Python `faulthandler` for a hung training loop, `gdb` / `perf` for a stalled C++ binary, `nvidia-smi` + PyTorch CUDA memory snapshot (`torch.cuda.memory._record_memory_history`) for an OOM or leak, `NCCL_DEBUG=INFO` + `TORCH_DISTRIBUTED_DEBUG=DETAIL` for a distributed deadlock, or live SLURM job stderr/sacct state. Capture a real artifact, never guess.
2. **Reduce the artifact to the smoking gun.** Isolate the exact blocked stack frame, the rank waiting on a collective mismatch, the tensor allocation chain that never frees, or the hot kernel starving the GPU. Parse large dumps in a subagent (**guard-the-context-window**), keep the reduced finding in the main thread. Pick each subagent's reasoning level per the Subagents section.
3. **Prove the mechanism before believing it.** Confirm the hypothesis cheaply on a small local run or targeted instrumentation (e.g., logging collective sequence numbers per rank, checking `tensor.grad_fn` retention, triggering the exact allocation loop on 2 batches) without launching a costly full run.
4. **Map the finding back to source.** Cite the exact file, symbol, and line that allocates, blocks, synchronizes, or diverges.
5. **Throughput checkpoint stays one line:** `throughput checkpoint: n/a, read-only forensics`.

**Reply:** the live signal captured, the reduced finding, how you proved the mechanism, the source location, and artifact paths. No fix unless asked; hand back to Bug fix or Perf issue once the cause is known.
