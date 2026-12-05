---
name: setup-elensho
description: Configure which models Elensho uses per role and at what reasoning budget. Detects your available models and writes an always-applied rule that overrides the skill defaults. Use for /setup-elensho, "configure elensho models", "elensho budget", or changing elensho's model choices.
---

# Setup Elensho

Write `~/.cursor/rules/elensho-models.mdc`, an always-applied rule overriding Elensho's per-role model defaults.

## Steps

### 1. Detect available models

Enumerate model slugs you can pass to `Task` in this session (preferring any harness models API/CLI if available). If none can be detected, ask the user to paste their available slugs. Never write an unconfirmed real slug; `inherit-parent` and `auto` are always valid.

### 2. Load current state

Start from step 5's defaults, or load `~/.cursor/rules/elensho-models.mdc` if it exists (treating `# budget` and role lines as current choices). Drop retired roles not in step 5 (`hardest tasks`, `architect runners`, `reflect tooling`, `why investigators`).

Apply these legacy-default migrations and tell the user which entries changed:

- In any rule, replace `gemini-4-neon-high` or any non-`gemini-4-neon-*` `gemini-4-*` entry inside a panel role (`arena runners`, `arena cross-judge pool`, `interrogate reviewers`) with `gemini-4-neon-xhigh`. Keep other Gemini 4 Neon levels.
- If the rule lacks `# defaults: 3`:
  - Replace an `arena cross-judge pool` containing exactly one `claude-fable-*`, one `claude-opus-*`, and one `gemini-*` (any order) with step 5's list (Fable and Opus share a vendor).
  - Replace `# budget: unlimited` with `large` (no role runs above `xhigh`).
  - If `# defaults: 2` is also missing, treat `grok-*` as an old slug: in `feature, refactoring`, `bug-fix`, `perf-issue`, `hillclimb`, or `swarm workers`, reset to step 5's default; in a panel role of one `claude-opus-*` + one old slug (any order), reset to step 5's list; in any other list, replace each old slug with `claude-opus-5-5-high-fast`.

Keep all other values (including `inherit-parent` and `auto`).

### 3. Budget, map, and confirm

**(a) Ask for a budget** (prefer AskQuestion with these exact labels, naming the current budget or noting `large` matches defaults):

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) Apply it.** Start from defaults, keeping user-changed families, lists, or aliases on re-runs (families follow **arena** Phase A, with Fable separate). Shift each role's default effort along `xhigh` > `high` > `medium` > `low`: `large` = 0 steps, `medium` = -1, `small` = -2 (clamped at `[low, xhigh]`). Update the effort token (last token, or token before `-fast`) of every real slug; if unavailable, pick the same family's highest detected slug at or below target, else mark needing choice. Keep `inherit-parent` and `auto` unchanged. Rules by family: Opus 5.5 always ends in `-fast` (`claude-opus-5-5-xhigh-fast` -> `high-fast` on `medium`, `medium-fast` on `small`; `high-fast` -> `medium-fast`/`low-fast`); Fable 5.2 and Gemini have no `-fast` slug; Gemini 4 Neon runs `low`..`xhigh` (no `max`), so panel entries map `large` -> `gemini-4-neon-xhigh`, `medium` -> `gemini-4-neon-high`, `small` -> `gemini-4-neon-medium`.

**(c) Show roles and confirm** (prefer AskQuestion). Display every role, flag any unavailable real slug, and list lines dropped in step 2. Let the user accept or change roles from detected slugs (`<= xhigh`) plus `inherit-parent` and `auto` (run on parent chat model). Role semantics: `arena runners` and `interrogate reviewers` spawn one subagent per list entry (aliases count); `arena cross-judge pool` picks the first entry from a non-parent vendor (Fable and Claude share a vendor; aliases never judge); `swarm workers` sets the default worker model unless a race overrides arms.

### 4. Validate

Every real slug must be detected and `<= xhigh`; `inherit-parent` and `auto` always pass. Stop and re-ask if any slug fails validation.

### 5. Write the rule

Overwrite `~/.cursor/rules/elensho-models.mdc` idempotently with `alwaysApply: true`, `# defaults: 3`, `# budget`, and every role line matching `elensho-mode`:

```
---
description: Elensho per-role model choices (overrides skill defaults)
alwaysApply: true
---
# Elensho model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. Confirm

Confirm the rule was written, applies to new sessions, and updates on re-run. Note that Claude Code and Codex configure models via their own agent settings rather than `~/.cursor/rules/`.
