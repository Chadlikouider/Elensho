### Runtime forensics

**You own the diagnosis. Instrument the live process or job; do not theorize from source.** Deliver a cited diagnosis, not a fix.

1. **Capture live signal.** Attach or instrument the running process or local minimal repro: `py-spy dump`/`record` or `faulthandler` (hung training loop), `gdb`/`perf` (stalled C++), `nvidia-smi` + `torch.cuda.memory._record_memory_history` (OOM/leak), `NCCL_DEBUG=INFO` + `TORCH_DISTRIBUTED_DEBUG=DETAIL` (distributed deadlock), or live SLURM stderr/`sacct`. Never guess.
2. **Isolate the smoking gun.** Pinpoint the blocked stack frame, mismatched collective rank, retained allocation chain, or starving kernel. Parse large dumps in a subagent (**guard-the-context-window**), keeping reduced findings in the main thread.
3. **Prove the mechanism cheaply** on a small local run or targeted instrumentation (per-rank collective sequence logs, `tensor.grad_fn` retention check, 2-batch repro of the allocation loop) without launching a full run.
4. **Map to source.** Cite exact file, symbol, and line that allocates, blocks, synchronizes, or diverges.
5. **Throughput checkpoint:** `throughput checkpoint: n/a, read-only forensics`.

**Reply:** live signal captured, reduced finding, mechanism proof, source location, and artifact paths. No fix unless asked; hand back to Bug fix or Perf issue once diagnosed.
