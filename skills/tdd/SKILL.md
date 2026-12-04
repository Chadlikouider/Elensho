---
name: tdd
description: "Lock down a numerical, algorithmic, data-pipeline, or C++/PyTorch bug with a cheap, deterministic failing regression test before fixing it. Use for /tdd, when the user asks for a regression test, or when a paper-grade bug has a fast local repro (synthetic tensors, reference oracle, gradcheck, split/leakage check). Skip for throwaway scratch code or slow training runs."
disable-model-invocation: true
---

# TDD for research code

When fixing a bug in paper-grade code with a cheap, deterministic local repro, turn the broken invariant into an executable failing test before editing the implementation. The goal is a fast regression test that fails on the bug and passes on the fix, catching silent errors that never crash.

Skip formal tests for disposable exploratory scripts, or when testing would require full datasets, multi-epoch training, cluster/multi-GPU setup, or brittle mocks. In those cases, use the smallest runnable repro script instead.

## Good research test oracles

Derive the expected result independently from the code under test. Good local checks for Python, PyTorch, and C++ research code include:

- **Small analytical cases.** Hand-computed outputs on tiny tensors (e.g. shape `(2, 4)`), edge lengths (0, 1, uneven last batch), or known closed-form identities.
- **Slow naive reference.** Compare a vectorized, fused, or C++/CUDA implementation against a straightforward pure-Python or NumPy loop on fixed-seed inputs, checking both outputs and gradients.
- **Mathematical and pipeline invariants.** `torch.autograd.gradcheck` or finite differences in `float64`, equivalence between one batch of size `B` and `K` accumulated microbatches of size `B/K`, padding-mask invariance (changing masked tokens does not change output or gradients), and disjoint train/val/test ID checks.
- **Determinism and state contracts.** Fixed-seed reproducibility, checkpoint save/reload equivalence, non-contiguous tensor strides, and explicit dtype handling (`fp32`, `bf16`, `int64`).

## Workflow

1. **Pin the broken invariant.** State the exact mathematical, numerical, or data contract that failed and the smallest synthetic input that triggers it.
2. **Choose the narrowest fast target.** Add the test to the closest existing `pytest` or C++ test target (or create a small focused test file if paper-grade code has none yet). Keep runtime to seconds on CPU or a single local GPU with no external downloads.
3. **Write the failing test first.** Fix the RNG seed, construct minimal synthetic inputs, and assert the exact expected value or invariant with explicit `rtol`/`atol` tolerances. White-box assertions on intermediate tensors, masks, or gradients are encouraged when they directly catch silent corruption.
4. **Run it before fixing.** Confirm it fails for the exact bug you diagnosed (not an import error, shape typo, or unrelated crash). Record the failing output.
5. **Apply the minimal fix.** Make the smallest root-cause fix in the implementation without changing unrelated behavior or hyperparameters.
6. **Rerun and check nearby contracts.** Confirm the new test passes alongside neighboring tests, and verify whether existing cached artifacts or checkpoints are invalidated.

## When a formal test is impractical

Use the closest cheap executable check instead: a standalone minimal repro script on a 2-batch slice, a fixed-seed golden-output diff, a C++ micro-harness, or a log assertion.

Prefer no test over a bad test. A bad test recomputes its expected value using the buggy code, relies on loose tolerances that hide numerical errors, mocks out the real tensor math, or takes minutes and large fixtures to run.

## Guardrails

- Never loosen `rtol`/`atol`, relax assertions, or change an expected reference value just to make a failing test pass unless the mathematical specification genuinely changed and you state why.
- Pin seeds and dtypes explicitly so the regression test never flakes.
- Keep fixtures tiny and synthetic; never commit large datasets or checkpoints for a unit test.
- If the bug affects sibling codepaths (for example, both a method and its baseline, or both forward and backward), lock down the primary failure first, then cover the sibling cases.

## Final response

Report the concrete evidence:

- The exact command and failing-before output of the regression test (or why a formal test was skipped and what minimal repro ran instead).
- The exact command and passing-after output, including dtypes and tolerances checked.
- Any sibling codepaths checked or prior results/caches invalidated by the fix.
