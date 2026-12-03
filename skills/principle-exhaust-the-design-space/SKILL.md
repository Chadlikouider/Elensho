---
name: principle-exhaust-the-design-space
description: "Apply when facing an open algorithmic, modeling, systems, or experimental design choice with no clear precedent. Test 2-3 cheap competing variants side by side on a toy or small setup before committing to a full pipeline."
disable-model-invocation: true
---

# Exhaust the Design Space

When an open research or systems design choice (loss formulation, data representation, C++ kernel strategy, scheduling policy, or pipeline layout) has no clear precedent, do not lock into the first plausible idea.

- Build 2-3 cheap, competing throwaway variants on a small synthetic or toy benchmark (per `playbooks/prototype.md`) and compare them under the same seed and budget.
- Measure what actually separates them (convergence, accuracy, numerical stability, throughput, memory, simplicity) before committing to a paper-grade implementation.
- Prefer the simplest variant that clears the bar unless a more complex one demonstrates a clear, repeatable advantage.
