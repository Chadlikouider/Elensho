---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# Arena

Open a todolist with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

Every candidate gets the same prompt as its contract.

1. State the artifact each candidate produces.
2. Derive a rubric of 3-6 concrete, gradeable criteria for Phase D; keep it hidden from candidates.
3. Read `arena runners` from `~/.cursor/rules/elensho-models.mdc` (default: `claude-fable-5-2-high`, `claude-opus-5-5-high-fast`, `gemini-4-neon-xhigh`). For `auto` or `inherit-parent`, omit `model` and spawn `generalPurpose`. If `Task` rejects a slug, use the nearest valid slug in that family or drop the seat (keep at least two runners) and note it. Family = longest matching prefix among `claude-fable-*`, `claude-*`, `gemini-*` (after stripping leading `cursor-`), else text before the first hyphen. Add seats for more design directions; repeat one model when work is generation-bound rather than judgment-sensitive. Set reasoning levels per **elensho-mode**'s Subagents section.
4. Give each candidate its own output location (git worktree if possible, else `/tmp/arena-<slug>/candidate-<n>/`).

## Phase B: Fan out

Spawn all N subagents in one message (`run_in_background: true`), each with the task, shared grounding path, own output path, and instructions to return the artifact plus a short rationale of alternatives considered and rejected. If one drops out, proceed with N-1 and note it.

## Phase C: Cross-judge

Once Phase B finishes, spawn one readonly judge from `arena cross-judge pool` in `~/.cursor/rules/elensho-models.mdc` (default: `claude-opus-5-5-high-fast`, `gemini-4-neon-xhigh`). Pick the first entry from a vendor different from the parent's (Fable counts as Claude; `auto`/`inherit-parent` is the parent model). If parent model is unknown, use the first real slug and note the vendor check was skipped. On slug rejection, fall back to nearest same-family slug, next pool entry, or skip the judge, and note it. While you read in Phase D, the judge scores candidates by path label against each rubric criterion and recommends a base.

## Phase D: Pick a base

Read every candidate end to end, score criterion by criterion (not holistic feel), and compare with the cross-judge. Agreement confirms the pick; disagreement signals bias or an ambiguous rubric, so read both rationales before deciding. Pick the base easiest to extend without breaking invariants; break ties by cleaner boundary or smaller API (Laziness Protocol).

## Phase E: Graft

Re-scan losing candidates for 1-2 elements worth porting into the base and integrate them by hand (**redesign-from-first-principles**) under one coherent mental model; never paste mechanically.

If candidates converge, note the consensus and keep it without grafting. If they wildly diverge, Phase A was under-specified, so reframe and re-run rather than averaging.

## Phase F: Verify

Verify the synthesized artifact per **prove-it-works**. If verification exposes a missed bug, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (return to Phase E). Never paper over it.

## Outputs

One synthesized artifact plus a brief note naming: the base and why, cross-judge verdict (or why Phase C skipped it), each graft and its source, rejected items and why, convergence or dropouts, and verification results.
