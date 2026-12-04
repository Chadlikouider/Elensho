---
name: technical-writing
description: "Academic CS writing standard for papers (LaTeX), abstracts, method and evaluation sections, figure and table captions, rebuttals, talks, thesis chapters, and experiment notes. Sharpens claims, tightens prose, aligns notation with code, and enforces evidence-backed scoping. Use for /technical-writing or when drafting or revising academic text."
disable-model-invocation: true
---

# Technical writing (academic CS)

Write so a busy, sceptical reviewer grasps your claim, method, and evidence on the first read.

- Cut every word carrying no technical or logical weight; prefer plain exact words ("use" over "utilize", "shows" over "demonstrates a compelling ability to").
- Separate **observation** (what numbers/proofs show), **hypothesis** (why), and **claim** (what follows); never blur them in one sentence.
- When a style rule reduces mathematical exactness, keep exactness and fix clarity another way.

## Match the deliverable

- **Abstract & Introduction:** problem, mechanical gap in prior work, your concrete idea, and main result with exact scope. Every contribution bullet maps to a later section, theorem, or table.
- **Method / Design:** lead with the core abstraction or invariant, then formalize. Define every symbol at first use; keep one symbol per quantity across paper, appendix, and code. State assumptions before theorems or algorithms.
- **Evaluation:** open each subsection with its research question. State datasets/workloads, baselines, hardware, compute budget, and seed/trial counts before interpreting numbers. Report variance (std, IQR, or CI) alongside point estimates and explain anomalies or negative results.
- **Figures & Tables (self-contained):** every caption states what is measured, key conditions (dataset, metric direction `$\uparrow$`/`$\downarrow$`, seed count, error-bar meaning), and the takeaway in one sentence.
- **Limitations & Threats to Validity:** name concrete failure regimes, scaling bottlenecks, and assumptions (single hardware family, synthetic workload, dataset bias) directly rather than hedging defensively.
- **Rebuttals:** answer each concern directly first; cite exact new runs (with spread), section edits, or clarifications. Stay matter-of-fact, never defensive or sycophantic.
- **Talks & Slides:** one claim per slide; use the minimum equation, diagram, or plot instead of prose blocks.

## Sentence-level discipline

- **Claim-first paragraphs:** open with the finding or claim, then evidence, mechanism, and qualification; never build suspense.
- **One thought per sentence:** split multi-clause sentences past ~25 words unless mathematical precision requires them.
- **Zero ambiguity:** keep "only" and "not" beside the word they modify; never leave a bare "this", "it", or "which" referring to an entire clause ("this reduces latency" -> "this caching step reduces latency").
- **Consistent naming:** one exact name per method, baseline, metric, and component across text, tables, figures, and macros.
- **Quantify:** replace "significantly faster" or "minimal overhead" with exact numbers, spread, and baseline ("reduces p99 latency by 23% +- 2% over Baseline X at batch size 32"). Reserve "statistically significant" for an explicit statistical test.
- **No hype or filler:** cut "novel", unsupported "state-of-the-art", "in recent years", "it is worth noting that", and throat-clearing openers.

## Evidence and LaTeX alignment

- **Trace every number:** every metric, count, ablation, and speedup must trace to a commit SHA, config, seeds, and saved log; flag any unsourced number.
- **Match code verbatim:** verify LaTeX equations, loss reductions (`mean` vs `sum`), hyperparameters, and algorithm steps match paper-grade code.
- **LaTeX hygiene:** one sentence per line for clean diffs; use `\label`/`\ref` (or `\cref`), `booktabs` (`\toprule`, `\midrule`, `\bottomrule`), consistent precision per column, and bold only results clearing variance overlap.

## Voice and cleanup

Apply **unslop** to every draft, caption, rebuttal, and commit message. Commit messages and experiment notes follow the same rules: state what changed, why, and exact verification evidence.
