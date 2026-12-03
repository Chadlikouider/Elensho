---
name: technical-writing
description: "Academic CS writing standard for papers (LaTeX), abstracts, method and evaluation sections, figure and table captions, rebuttals, talks, thesis chapters, and experiment notes. Sharpens claims, tightens prose, aligns notation with code, and enforces evidence-backed scoping. Use for /technical-writing or when drafting or revising academic text."
disable-model-invocation: true
---

# Technical writing (academic CS)

Write so a busy, sceptical reviewer understands your claim, method, and evidence on the first read.

- Cut every word that carries no technical or logical weight.
- Prefer plain, exact English over ornate phrasing ("use", not "utilize"; "shows", not "demonstrates a compelling ability to").
- Separate **observation** (what the numbers or proofs show) from **hypothesis** (why you think it happens) and **claim** (what you argue follows). Never blur them in the same sentence.
- When a rule makes a mathematical or technical sentence less exact, keep exactness and fix clarity another way.

## Match the deliverable

Pick the section or artifact first; each has a distinct job.

- **Abstract & Introduction.** State the problem, why existing approaches fall short (mechanically, not vaguely), your concrete idea, and the main quantitative/theoretical result with exact scope. Every contribution bullet must map to a section, theorem, or table later in the paper.
- **Method / Design.** Lead with the core abstraction or invariant, then formalize. Define every symbol at first use and keep one symbol per quantity throughout the paper, appendix, and code. State assumptions explicitly before theorems or algorithm boxes.
- **Evaluation / Experiments.** Open each subsection with the research question it answers. State dataset/workload, baselines, hardware, compute budget, and seed/trial count before interpreting numbers. Report variance (std, IQR, or CI) alongside point estimates and explain anomalies or negative results instead of hiding them.
- **Figures & Tables (self-contained).** A reader skimming only figures and tables must grasp the takeaway. Every caption states: what is plotted/measured, key experimental conditions (dataset, metric direction `$\uparrow$`/`$\downarrow$`, seed count, error-bar meaning), and the main takeaway in one sentence.
- **Limitations & Threats to Validity.** Name concrete failure regimes, scaling bottlenecks, and experimental assumptions (single hardware family, synthetic workload, dataset bias). Honest scoping strengthens credibility more than defensive hedging.
- **Rebuttals & Reviews.** Lead with a direct answer to each reviewer concern. Cite exact new experiments (with seed spread), section/line edits, or clarifications. Stay matter-of-fact; never be defensive or sycophantic.
- **Talks & Slides.** One claim per slide. Replace prose paragraphs with the minimum equation, diagram, or plot that carries the point.

## Sentence-level discipline

- **Claim-first paragraphs.** Put the topic claim or finding in the first sentence; follow with evidence, mechanism, and qualification. Do not build suspense toward a reveal at the end of a paragraph.
- **One thought per sentence.** Split dense multi-clause sentences (especially past ~25 words) unless mathematical phrasing genuinely requires it.
- **Zero ambiguity.** Place "only" and "not" next to the exact word they modify. Never leave a bare "this", "it", or "which" pointing vaguely at an entire preceding clause ("this reduces latency" -> "this caching step reduces latency").
- **Consistent naming.** Call each method, baseline, metric, and component by one exact name everywhere in text, tables, figures, and LaTeX macros.
- **Quantify instead of hand-waving.** Replace "significantly faster", "vastly improves", or "minimal overhead" with the exact number, spread, and baseline ("reduces p99 latency by 23% +- 2% over Baseline X at batch size 32"). Reserve "statistically significant" strictly for an explicit statistical test.
- **No hype or filler.** Delete "novel", "state-of-the-art" (unless backed by an explicit comparison), "in recent years", "it is worth noting that", and empty throat-clearing openers.

## Evidence and code alignment (LaTeX & repo)

- **Trace every number.** Every metric, parameter count, ablation entry, and speedup in `.tex` tables or prose must trace to a real commit SHA, config, seed set, and saved log. Flag any number whose source log is missing.
- **Match notation to code.** Check that equations, loss reductions (`mean` vs `sum`), hyperparameters, and algorithm steps in LaTeX match the paper-grade implementation verbatim.
- **LaTeX hygiene.** Keep one sentence per line in `.tex` files so git diffs stay clean. Use `\label`/`\ref` (or `\cref`), `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) for tables, consistent units/decimal places per column, and bolding only for results that actually clear variance overlap.

## Voice and cleanup

- Apply the **unslop** skill to every draft, caption, rebuttal, and commit message this skill touches. That skill owns the AI-tell catalog (filler vocabulary, forced triplets, em dashes, vague attributions, generic closers).
- Keep commit messages and experiment notes under the same clarity rules: state what changed, why, and the exact verification or run evidence.
