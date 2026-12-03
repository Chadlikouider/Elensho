# Prompts worth copying

Swap in real paths, configs, and done checks. Informal wording works.

## Understand

- `/in-your-own-words <reviewer comment or advisor feedback>`
- `/sharpen <the research prompt you are about to send>`
- `/reframe <your informal description of the method or problem>`
- `/rstack-mode investigate why <metric or loss> diverges after step <N>. give me what we know, what logs you read, and your top hypotheses. do not edit code yet.`
- `use /how to explain <module or C++ extension>. then use /why to trace why <threshold or flag> was added.`
- `/recall my work on <experiment or ablation> from the last two weeks.`
- `/teach me how <baseline or kernel> works and why it is shaped this way.`
- `/rstack-mode pick up this branch from decisions.tsv. list what is verified and continue without redoing finished runs.`

## Build and debug

- Exploratory probe: `/rstack-mode exploratory prototype in scratch/ to test whether <idea A> beats <idea B> on <toy task>. keep it disposable.`
- Silent bug: `/rstack-mode <symptom, e.g. val loss differs between batch sizes>. build a minimal 2-batch repro first, find the root cause, fix it, and verify.`
- Cheap regression test: `/rstack-mode repro <indexing or broadcasting bug> first. if there is a cheap unit test path, /tdd it, then fix and rerun.`
- Paper-grade pipeline: `/rstack-mode paper-grade implementation of <method>. seed all RNGs, log commit SHA and config, run a 10-step smoke test on <small split>, and stop before launching the full sweep.`
- Cleanup for release: `/rstack-mode refactor scratch/<script>.py into the paper-grade codebase with zero numerical change. record a fixed-seed golden run first and prove outputs match after.`
- Bottleneck: `/rstack-mode <training step or C++ kernel> takes <time> on <fixture>. profile it, fix the measured limiter, verify numerical equivalence, and show before/after numbers.`

## Iterate and plan

- Hillclimb: `/rstack-mode hillclimb <val metric> on <config>. freeze the val harness first, never touch test, log every try in decisions.tsv, confirm before any run over 10 minutes.`
- Design fork: `/rstack-mode we need a clean <loader/trainer/evaluator> interface. /architect it first, and settle open questions with cheap prototypes.`
- Multi-model bakeoff: `/arena design <benchmark harness or C++ kernel> for <constraints>.`
- Research campaign plan: `/rstack-mode write a multi-phase plan for <paper experiments>: baselines, method, ablations, and analysis scripts, with cheap pre-flight checks and compute gates.`

## Audit and write

- Adversarial code audit: `/interrogate this experiment pipeline for data leakage, seed bugs, or unfair baseline settings. prove every finding with a run.`
- Adversarial draft audit: `/interrogate section 4 and table 2 against our actual code, configs, and raw logs in runs/. act like a sceptical reviewer.`
- Silent downstream risk: `/blast-radius of changing <preprocessing or tokenizer> on existing checkpoints and eval scripts.`
- Vet a number: `/benchmark-checklist on <speedup or accuracy claim> from <run log or script>.`
- Paper prose: `/technical-writing revise section 3 in paper/method.tex for clarity, tighter claims, and consistent notation, then /unslop it.`
- Parallel checks: `/swarm verify every config in configs/ passes a 2-step dry run and logs commit SHA and seed.`

## Away and back

- `/rstack-mode run local debugging on <repro> until the assertion passes. keep a decision log in decisions.tsv. do not submit SLURM jobs. stop after 6 failed hypotheses and explain why.`
- `/show-me-your-work audit decisions.tsv and summarize what happened.` Read its Attention section first.
- `/ketchup` catches you up on this chat since your last message and lists every decision waiting on you.
- `/reflect capture what went wrong in this session so our skills catch it next time.`
- `/bro` restates the last reply in plain words.
