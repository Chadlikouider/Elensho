### Multi-phase plan

**You own the plan, not execution.** Deliver a phase-by-phase checklist an owner can run and you can audit from saved evidence. Do not implement.

1. **Skip trivial work.** If 1-2 files with an obvious approach suffice, say so and stop.
2. **Settle empirical/design forks cheaply first.** Prototype ambiguous choices on a tiny setup (`playbooks/prototype.md`) before planning. Ask the user only about research direction, scope, or compute budget that no cheap run can settle.
3. **Write the plan file.** Open with the goal/claim, lifecycle (exploratory vs paper-grade), ordered phase IDs, and dependency graph (parallelizable phases in isolated dirs/worktrees, blockers, and touched files/datasets). Give each phase a checkable end state:
   - Dependencies and inputs (commit/data/config prerequisites)
   - Files or scripts edited/created
   - Cheap pre-flight check (local toy run, unit test, shape/leakage assertion)
   - Compute budget and confirmation gate (flag cluster jobs, multi-hour sweeps, held-out test, or artifact deletion)
   - Expected outputs and pass predicate (metrics with seed count/spread, equivalence tolerance, log/figure paths)
4. **Separate eval integrity from method work.** Pin the eval harness and baselines in an early blocking phase; isolate held-out test evaluation in a final gated phase.
5. **Hand back the plan path and stop.** Execute only after user approval.

**Reply:** plan path, phase IDs with dependencies and confirmation gates, compute hotspots, and what remains unproven.
