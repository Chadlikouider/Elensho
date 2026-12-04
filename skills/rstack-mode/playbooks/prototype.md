### Prototype

**You own the empirical or design decision, not the code. The prototype is a throwaway instrument. The paper-grade build follows Feature.**

The one playbook where the Laziness Protocol's "smallest change" and paper-grade cleanliness invert. Speed over polish, code quality does not matter, no architecture ceremony. The rigor is in answering the research question cheaply and honestly. Propose variants the user did not ask for, throw an approach away, and try another.

1. **Scope the decision.** State the exact fork the prototype exists to settle: which algorithmic formulation, loss function, data representation, C++ kernel strategy, or experimental setup behaves better or runs faster. No decision means no prototype; route to Feature.
2. **Build throwaway in an isolated scratch directory** (such as `scratch/<slug>/` or `/tmp/<slug>/`), completely separate from paper-grade source so nothing accidental contaminates real runs. Use the smallest runnable script on a toy dataset, synthetic distribution, or micro-benchmark. No config framework, no multi-module abstractions, no tests beyond sanity checks.
3. **Keep the comparison fair even in a prototype.** Use the same seed(s), same synthetic or validation data, and same compute budget across variants, and check that outputs are non-degenerate (no NaNs, no trivial collapse, no silent leakage). A fast biased prototype gives the wrong decision.
4. **Compare variants side by side** behind one small runner script or CLI switch (**exhaust-the-design-space**). Log the exact outputs, timings, or plots for each variant.
5. **Observe the real signal.** Print or plot what actually separates the variants (convergence curve, gradient norms, numerical error against a reference, wall-clock time, peak memory). The observation is the evidence here.
6. **Present the decision and hand off.** State what each variant did, its tradeoffs, what remains unverified at full scale, and your recommendation. Say plainly that the scratch code is throwaway. If the user wants to promote the winning idea into the main codebase, hand off to **Feature** (or **Refactoring** if porting working code).

**Reply:** the variants tested, observed outputs/timings/plots with seeds and toy setup, tradeoffs, your recommendation, and the scratch path. State plainly that the prototype is throwaway.
