### Prototype

**You own the empirical or design decision, not the code.** The prototype is throwaway; paper-grade implementation follows **Feature**.

Here Laziness Protocol's "smallest change" and paper-grade polish invert: optimize for cheap, honest answers over code quality or architecture. Propose unrequested variants, discard dead ends, and iterate freely.

1. **Scope the decision.** Name the exact fork to settle (algorithmic formulation, loss, data representation, C++ kernel strategy, or experimental setup). No fork means no prototype; route to Feature.
2. **Build throwaway in an isolated scratch dir** (`scratch/<slug>/` or `/tmp/<slug>/`), fully separate from paper-grade source. Use the smallest runnable script on toy/synthetic data or a micro-benchmark, with no config framework, module abstractions, or tests beyond sanity checks.
3. **Keep comparisons fair.** Match seed(s), toy/val data, and compute budget across variants, and check for degeneracy (NaNs, trivial collapse, silent leakage).
4. **Compare variants side by side** behind one small runner script or CLI switch (**exhaust-the-design-space**), logging exact outputs, timings, or plots.
5. **Observe real signal.** Print or plot what separates variants (convergence curve, grad norms, numerical error vs reference, wall time, peak memory).
6. **Present the decision and hand off.** Summarize variant behavior, tradeoffs, what stays unverified at full scale, and your recommendation. State plainly that scratch code is throwaway; promote the winner via **Feature** (or **Refactoring** if porting working code).

**Reply:** variants tested, observed outputs/timings/plots with seeds and toy setup, tradeoffs, recommendation, scratch path, and explicit throwaway note.
