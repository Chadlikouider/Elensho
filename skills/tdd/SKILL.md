---
name: tdd
description: "Lock down a numerical, algorithmic, data-pipeline, or C++/PyTorch bug with a cheap, deterministic failing regression test before fixing it. Use for /tdd, regression tests, or paper-grade bugs with a fast local repro. Skip for throwaway scratch code or slow training runs."
disable-model-invocation: true
---

# TDD for research code

For paper-grade bugs with a fast local repro, make the broken invariant fail in a deterministic test before editing the implementation. Skip formal tests for exploratory scratch code or bugs needing full datasets, multi-epoch training, or cluster runs; run a minimal repro script instead.

## Workflow

1. **Choose an independent oracle.** Never compute expected values with the buggy code. Use tiny hand-computed tensors, a slow pure-Python/NumPy reference, `gradcheck`/finite differences in `float64`, or invariants (microbatch equivalence, padding-mask invariance, split disjointness, checkpoint round-trip, non-contiguous strides). Assert internal tensors, masks, or gradients directly when catching silent bugs.
2. **Write the failing test first.** Add it to the closest fast `pytest` or C++ target using tiny synthetic inputs, a fixed seed, and explicit dtype and `rtol`/`atol`. Keep runtime to seconds with no external downloads.
3. **Confirm the failure.** Run the test before fixing and verify it fails for the diagnosed bug, not a setup error.
4. **Fix minimally and rerun.** Land the smallest root-cause fix, rerun the test and neighboring checks, cover sibling codepaths (e.g. baselines or backward passes) if affected, and note any invalidated caches or checkpoints.

## Guardrails

- Never loosen `rtol`/`atol` or alter expected reference values just to force a pass.
- Prefer a targeted minimal repro over a bad test (mocked math, loose tolerances, large fixtures, or flaky RNG).

**Reply:** failing-before and passing-after commands and verbatim outputs (with dtype and tolerance), or why a formal test was skipped and what repro ran instead, plus any invalidated caches/checkpoints.
