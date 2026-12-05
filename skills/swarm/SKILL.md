---
name: swarm
description: "Fan out N parallel workers, drain them, and return one report. Use for /swarm, 'swarm this', or parallel coverage, races, gauntlets, and exploration."
disable-model-invocation: true
---

# Swarm

Open a todolist with one entry per phase (Frame, Fan out, Aggregate, Report) before launching anything.

## Phase A: Frame

1. State the done predicate and required artifact or report.
2. Pick the shape: partition into slices, race N workers on identical briefs, or mix both. For races/mixed shapes, declare `first pass`, `rank all`, or `best-of` up front.
3. Read `swarm workers` from `~/.cursor/rules/elensho-models.mdc` (default: `claude-opus-5-5-high-fast`; omit `model` for `auto` or `inherit-parent`). On slug rejection, fall back to the default, then the closest valid same-family slug from the error message, and note it. For model races, name each arm's model up front. Set reasoning levels per **elensho-mode**'s Subagents section.
4. Give each writing worker its own writable output. When verifying or measuring commits, name exact SHAs in every brief (plus sample count, sample definition, and order for measurements) and require workers to echo them back.

## Phase B: Fan out

Spawn all N workers in one message (`subagent_type: generalPurpose`, `environment: "cloud"`, `run_in_background: true`, and the step 3 model if set). Use `environment: "local"` only when a worker needs local machine access. Pass `cloud_base_branch` when starting from a non-default pushed branch.

Every brief stands alone: goal, scope, exact slice or race arm, verification method, and report format (`PASS`, `ISSUES`, or `BLOCKED` with evidence; `ISSUES` must list every provable defect, not just the first). If a worker drops out, proceed with N-1 and note it.

## Phase C: Aggregate

Drop any result missing its brief's required SHAs or method and respawn once; after a second miss, record a gap (never a pass). Require every slice for coverage; apply the declared selection rule for races. Never paste raw dumps.

## Phase D: Report

Return one consolidated in-chat report: result table, issue one-liners, gaps or dropouts, and the race rule if used.
