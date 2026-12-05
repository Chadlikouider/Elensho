# Prompts worth copying

Swap in real paths, configs, and done checks.

## Understand

- `/in-your-own-words <reviewer comment or advisor feedback>`
- `/sharpen <prompt you are about to send>`
- `/reframe <informal description of method or problem>`
- `/elensho-mode investigate why <metric/loss> diverges after step <N>. give logs read and top hypotheses. do not edit code.`
- `use /how on <module/C++ ext>, then /why on <threshold/flag>.`
- `/recall my work on <experiment> from the last two weeks.`
- `/teach me how <baseline/kernel> works and why it is shaped this way.`
- `/elensho-mode pick up this branch from decisions.tsv without redoing finished runs.`

## Build and debug

- Exploratory: `/elensho-mode exploratory prototype in scratch/ comparing <A> vs <B> on <toy task>. keep it disposable.`
- Silent bug: `/elensho-mode <symptom, e.g. val loss varies with batch size>. minimal 2-batch repro first, fix root cause, verify.`
- Regression test: `/elensho-mode repro <indexing/broadcast bug> first; if cheap, /tdd it, then fix and rerun.`
- Paper-grade: `/elensho-mode paper-grade <method>. seed RNGs, log commit SHA and config, run 10-step smoke test on <small split>, stop before full sweep.`
- Refactor: `/elensho-mode refactor scratch/<script>.py into paper-grade code with zero numerical change; pin a fixed-seed golden run first.`
- Perf: `/elensho-mode <step/C++ kernel> takes <time> on <fixture>. profile, fix measured limiter, verify numerical equivalence, show before/after.`

## Iterate and plan

- Hillclimb: `/elensho-mode hillclimb <val metric> on <config>. freeze val harness, never touch test, log in decisions.tsv, ask before runs >10 min.`
- Design: `/elensho-mode /architect <loader/trainer/evaluator> interface; settle forks with cheap prototypes.`
- Bakeoff: `/arena design <benchmark harness or C++ kernel> for <constraints>.`
- Plan: `/elensho-mode multi-phase plan for <paper experiments>: baselines, method, ablations, analysis scripts, pre-flight checks, compute gates.`

## Audit and write

- Code audit: `/interrogate this pipeline for leakage, seed bugs, or unfair baselines; prove every finding with a run.`
- Draft audit: `/interrogate section 4 and table 2 against code, configs, and logs in runs/ like a sceptical reviewer.`
- Blast radius: `/blast-radius of changing <preprocessing/tokenizer> on existing checkpoints and eval scripts.`
- Vet number: `/benchmark-checklist on <claim> from <log/script>.`
- Paper prose: `/technical-writing revise section 3 in paper/method.tex for tighter claims and consistent notation, then /unslop it.`
- Parallel checks: `/swarm verify every config in configs/ passes a 2-step dry run and logs commit SHA and seed.`

## Away and back

- `/elensho-mode debug <repro> locally until assertion passes. log in decisions.tsv. no SLURM jobs. stop after 6 failed hypotheses.`
- `/show-me-your-work audit decisions.tsv and summarize.` (Read Attention first.)
- `/reflect capture session lessons for our skills.`
- `/bro` restates the last reply in plain words.
