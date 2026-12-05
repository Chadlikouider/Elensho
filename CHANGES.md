# CHANGES — pstack to Elensho

File-by-file triage record documenting how upstream `pstack` (by Lauren Tan / poteto) was adapted into **Elensho** for CS research (Python, PyTorch, C++, SLURM/GPU clusters, LaTeX) across Claude Code, Cursor, and Codex.

Every change was committed in grouped commits on top of the untouched upstream baseline so any group can be inspected or reverted independently.

## Entry Skill, Meta Skills & Support Files

| Path (upstream → Elensho) | Decision | Reason / What changed |
|---|---|---|
| `skills/poteto-mode/SKILL.md` → `skills/elensho-mode/SKILL.md` | **Rename + Rewrite** | Renamed entry skill to `elensho-mode` targeting `lab-agent`. Added explicit Exploratory vs Paper-grade lifecycles, pre-flight smoke check rule, research pause gates (expensive compute jobs, deleting checkpoints/results, altering eval protocols), and updated the 14-principle index and 14-playbook list. |
| `skills/poteto-mode/worker.md` → `skills/elensho-mode/worker.md` | **Rewrite** | Removed PR title/body/draft rules; added research stop conditions (expensive runs, deleting checkpoints/data, changing eval splits/metrics) and evidence-file pointers. |
| `skills/poteto-mode/references/bugbot-triage.md` | **Delete** | Only used by the deleted PR babysitting workflow. |
| `skills/poteto-mode/scripts/watch-pr/*`, `bootstrap.ts`, `package.json`, `bun.lock` | **Delete** | GitHub PR/stack polling CLI used only by deleted PR workflows. |
| `skills/poteto-mode/scripts/worktree-audit.sh` | **Delete** | Deleted alongside the worktree-cleanup playbook. |
| `skills/poteto-help/` → `skills/elensho-help/` (+ `references/prompting.md`, `references/recipes.md`) | **Rename + Rewrite** | Renamed to `elensho-help`. Removed deleted skills/playbooks, updated install/links for Elensho across Claude Code, Cursor, and Codex, and replaced product/PR prompt recipes with research workflows. |
| `skills/setup-pstack/SKILL.md` → `skills/setup-elensho/SKILL.md` | **Rename + Rewrite** | Renamed to `setup-elensho` writing `~/.cursor/rules/elensho-models.mdc`. Removed optional prompts for deleted verification skills while keeping harness model-mapping mechanics intact. |

## Playbooks (`skills/elensho-mode/playbooks/`)

| Playbook | Decision | Reason / What changed |
|---|---|---|
| `opening-a-pr.md` | **Delete** | No PR merge pipeline or `/deslop` workflow. |
| `babysit.md` | **Delete** | Polls CI and triages PR review-bot threads; no PR pipeline. |
| `shipping.md` | **Delete** | Lands stacked PRs bottom-up via `gh`/`origin`. |
| `autopilot-full.md` | **Delete** | Autonomous PR-owner fleet merging a PR queue onto trunk. |
| `autopilot-stack.md` | **Delete** | Stacked-PR variant of `autopilot-full`. |
| `visual-parity.md` | **Delete** | Pixel-exact UI migration verified by screenshot diffs. |
| `eval.md` | **Delete** | Blinded multi-model prompt/skill judging; excluded per triage. |
| `worktree-cleanup.md` | **Delete** | macOS/Xcode simulator and PR-merged worktree cleanup; excluded per triage. |
| `hillclimb.md` | **Rewrite** | Added strict val/test split separation (never hillclimb on held-out test), multi-seed noise-floor checks, commit/config/seed provenance in `decisions.tsv`, cheap pre-flight checks, and compute/protocol pause gates; removed PR step. |
| `bug-fix.md` | **Rewrite** | Replaced UI/CLI control skills with minimal local repros (tiny batch/synthetic tensor/C++ unit); called out silent research bugs (loss axis, leakage, broadcasting, dtype, RNG drift); removed PR step. |
| `feature.md` | **Rewrite** | Split rigor explicitly between Exploratory (scratch, fast, minimal ceremony) and Paper-grade (seeded, config-tracked, pre-flight verified); removed PR step. |
| `prototype.md` | **Rewrite** | Reframed from HTML/CSS UI mockups to disposable research scratch scripts (toy datasets, synthetic tests, fair-seed quick ablations). |
| `perf-issue.md` | **Rewrite** | Replaced app control skills with `torch.profiler`, `nsys`/`ncu`, `py-spy`/`cProfile`, and `perf`; required explicit numerical equivalence checks after every optimization; removed PR step. |
| `refactoring.md` | **Rewrite** | Reframed around exploratory → paper-grade promotion with fixed-seed golden runs for numerical equivalence and cross-checking configs/SLURM/plotting scripts; removed PR step. |
| `runtime-forensics.md` | **Rewrite** | Replaced browser CDP diagnostics with live research process/cluster tooling (`py-spy`, `faulthandler`/`gdb`, CUDA memory history, `NCCL_DEBUG`, SLURM stderr). |
| `trace-forensics.md` | **Rewrite** | Broadened from DevTools/spindump captures to PyTorch profiler traces, `nsys` sqlite exports, CUDA memory snapshots, `perf.data`, and training logs. |
| `multi-phase-plan.md` | **Rewrite** | Replaced stacked-PR checklists with research phases (baselines/harness → method → ablations → analysis), pre-flight checks, and compute confirmation gates. |
| `autonomous-run.md` | **Rewrite** | Replaced PR rules with explicit compute caps and hard pause gates for expensive runs, deletions, and protocol changes. |
| `authoring-a-skill.md` | **Rewrite** | Replaced PR landing step with local validation and clean commits; emphasized research-phrased trigger descriptions. |
| `investigation.md` | **Keep** (minor cleanup) | Read-only subsystem tracing transfers unchanged; removed one dead mention of PR/babysit. |
| `pause-safely.md` | **Keep** | Clean `wip:` commit and off-context resume note transfers unchanged. |
| `session-pickup.md` | **Keep** | Resuming from prior trail and git state without redoing finished work transfers unchanged. |

## Standalone & Workflow Skills (`skills/*/SKILL.md`)

| Skill | Decision | Reason / What changed |
|---|---|---|
| `make-bot-ui` | **Delete** | Builds a Tailscale web UI for Grok Bot webhooks; unrelated to research. |
| `ketchup-video` | **Delete** | Renders silent MP4 slide videos of UI screenshots and PR stacks. |
| `automate-me` | **Delete** | Personal `-mode` generator; excluded per triage. |
| `create-formal-verification-skill` | **Delete** | TLA+/Lean/SMT skill generator; excluded per triage. |
| `maintain-formal-verification-skill` | **Delete** | Companion upkeep loop for formal verification skills; excluded per triage. |
| `statechart` | **Delete** | TLA+/Lean 4 Mermaid visualizer and test corpus; excluded per triage. |
| `create-verification-skill` | **Delete** | Playwright/CDP/PTY app feature-map generator; excluded per triage. |
| `maintain-verification-skill` | **Delete** | Companion upkeep loop for app verification skills; excluded per triage. |
| `no-comments` | **Delete** | Aggressive TS-style comment stripper; excluded per triage. |
| `typescript-best-practices` | **Delete** | TypeScript-specific guide; stack is Python/PyTorch/C++/LaTeX. |
| `benchmark-checklist` | **Rewrite** | Adapted 7-question measurement audit for GPU/CUDA sync, warmup/contention, equal baseline tuning, multi-seed variance, physical FLOP/bandwidth limits, and commit/config/hardware provenance. |
| `blast-radius` | **Rewrite** | Shifted silent breakage hunting from PRs/React/DBs to cached datasets/checkpoints, RNG call order, tensor broadcasting/dtypes, C++ stride assumptions, and shared eval/baseline helpers. |
| `correct` | **Rewrite** | Replaced CI/PR hooks with paper-grade local structural guards (strict config schemas, shape/dtype/leakage assertions, pre-flight smoke checks). |
| `figure-it-out` | **Rewrite** | Scaled rigor to exploratory vs paper-grade lifecycle, added compute/protocol pause gates, and aligned provenance with `decisions.tsv`. |
| `interrogate` | **Rewrite** | Added two adversarial modes: **Code & Experiment** (runnable probes for leakage, seed bugs, broken baselines, C++/CUDA edge cases) and **Claims & Draft** (sceptical peer-reviewer audit of LaTeX claims/tables against real code, configs, and raw logs). |
| `ketchup` | **Delete** | Chat-summary/approval brief built for managing parallel cloud PR agents; redundant with `show-me-your-work` and `recall`. |
| `recall` | **Rewrite** | Replaced Slack/tickets/prod-error sweeps with local research records (git history, `decisions.tsv`, configs, run logs, LaTeX drafts) and research status tags. |
| `show-me-your-work` | **Rewrite** | Adapted append-only `decisions.tsv` guidance and cross-model review to experiment provenance (commit SHA, config, seed, raw log path, logging negative results and reverts); preserved `scripts/log.sh` and TSV template compatibility. |
| `technical-writing` | **Rewrite** | Rebuilt from scratch for academic CS writing (LaTeX papers, abstracts, method/evaluation sections, self-contained figure/table captions, limitations, rebuttals, talks, and code-to-notation alignment). |
| `why` | **Rewrite** | Shifted historical record sources from PR discussions to git history, config diffs, `decisions.tsv` trails, experiment logs, and paper/lab notes. |
| `architect` | **Keep** | Sketching types, signatures, and module boundaries transfers unchanged. |
| `arena` | **Keep** (ref update) | Parallel competing attempts + cross-judge + grafting transfers unchanged; updated `elensho-models.mdc` and `elensho-mode` references. |
| `bro` | **Keep** | Restating the last message in plain human language transfers unchanged. |
| `how` | **Keep** | Read-only subsystem exploration transfers unchanged. |
| `in-your-own-words` | **Keep** | Restating goal and problem before starting transfers unchanged. |
| `reflect` | **Keep** | Mining a finished transcript for durable skill edits transfers unchanged. |
| `reframe` | **Keep** | Teaching expert cross-field terminology with verified citations transfers unchanged. |
| `sharpen` | **Keep** | Deepening a prompt with rawer sources and external checks transfers unchanged. |
| `swarm` | **Keep** (ref update) | Parallel fan-out/aggregate transfers unchanged; updated `elensho-models.mdc` and `elensho-mode` references. |
| `tdd` | **Rewrite** | Rebuilt for Python/PyTorch/C++ research regression tests (analytical cases, naive references, `gradcheck`, microbatch/mask/leakage invariants, explicit tolerances and seeds, lifecycle skip criteria). |
| `teach` | **Keep** | Progressive plain-English explanation with step-by-step diagrams transfers unchanged. |
| `unslop` | **Keep** | Cutting AI writing tells transfers unchanged. |

## Principles (`skills/principle-*/SKILL.md`)

| Principle | Decision | Reason / What changed |
|---|---|---|
| `principle-experience-first` | **Delete** | Product/UX tradeoff principle ("user delight", UI polish); does not apply to research claims. |
| `principle-exhaust-the-design-space` | **Rewrite** | Reframed from novel UI interactions to open algorithmic, modeling, systems, and experimental design forks tested cheaply on toy setups. |
| `principle-never-block-on-the-human` | **Rewrite** | Kept autonomy for cheap, reversible local edits while adding explicit pause gates for expensive compute jobs, deleting results/checkpoints, changing eval protocols/splits, and touching held-out test sets. |
| `principle-type-system-discipline` | **Delete** | Framed around typed web/backend services (branded primitives, RPC payloads, DB rows, generated schemas); poor fit for Python/PyTorch/C++ research code. |
| `principle-attack-the-premise` | **Keep** | Transfers unchanged. |
| `principle-boundary-discipline` | **Delete** | Backend rule discouraging internal checks; in PyTorch/NumPy research code, internal shape/dtype/finiteness assertions are often essential. |
| `principle-build-the-lever` | **Keep** | Transfers unchanged. |
| `principle-encode-lessons-in-structure` | **Keep** | Transfers unchanged. |
| `principle-explain-the-number` | **Keep** | Transfers unchanged. |
| `principle-fix-root-causes` | **Keep** | Transfers unchanged. |
| `principle-foundational-thinking` | **Keep** | Transfers unchanged. |
| `principle-guard-the-context-window` | **Keep** | Transfers unchanged. |
| `principle-laziness-protocol` | **Keep** | Transfers unchanged. |
| `principle-make-operations-idempotent` | **Delete** | Distributed-systems/ops reconciliation rule; unnecessary overhead outside standard checkpointing. |
| `principle-migrate-callers-then-delete-legacy-apis` | **Delete** | Monorepo internal-API deprecation rule; deleting stale scripts/paths is already covered by `subtract-before-you-add` and `laziness-protocol`. |
| `principle-minimize-reader-load` | **Keep** | Transfers unchanged. |
| `principle-model-the-domain` | **Delete** | Pushes state machines, reducers, and registries that encourage over-engineering in research scripts. |
| `principle-outcome-oriented-execution` | **Delete** | Enterprise multi-sprint migration rule; does not fit research repos and conflicts with small verifiable steps. |
| `principle-prove-it-works` | **Keep** | Transfers unchanged. |
| `principle-redesign-from-first-principles` | **Keep** | Transfers unchanged. |
| `principle-separate-before-serializing-shared-state` | **Delete** | Removed per triage; isolated worktrees and output directories remain directly specified in playbooks where needed. |
| `principle-sequence-verifiable-units` | **Delete** | Removed per triage; small checked steps remain directly specified in playbooks where needed. |
| `principle-subtract-before-you-add` | **Keep** | Transfers unchanged. |
| `principle-test-behavior-not-implementation` | **Delete** | Production black-box API testing rule; in ML/systems research, white-box checks on internal tensors, gradients, and masks are often essential. |

## Agents, Automations, Docs & Metadata

| Path | Decision | Reason / What changed |
|---|---|---|
| `agents/lab-agent.md` | **Rewrite** | Kept agent name `lab-agent`; updated routing target and instructions from `lab-mode` to `elensho-mode`. |
| `agents/comment-sicko.md` | **Delete** | Deleted alongside `no-comments`. |
| `automations/` | **Keep (empty)** | Left empty on disk as requested. |
| `docs/01-setup.md` .. `docs/06-verify-and-ship.md` | **Keep (empty)** | Left empty stubs in place as requested. |
| `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json` | **Rewrite (minor)** | Updated plugin keywords (`pstack`/`lab-mode` → `elensho`/`elensho-mode`/`research`). |
| `README.md` | **Rewrite** | Updated overview, playbooks/skills/principles inventory, install instructions for Claude Code/Cursor/Codex, and attribution to poteto. |
| `LICENSE` | **Added** | Added MIT License crediting Lauren Tan (poteto) and Kouider Chadli. |
| `CHANGES.md` | **Added** | Recorded the complete decision log for every upstream file. |
