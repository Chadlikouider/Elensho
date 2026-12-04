### Multi-phase plan

**You own the plan, not the execution. The plan is a checklist an owner runs phase by phase and you audit from saved evidence.** The plan is the deliverable. Do not implement.

1. **Skip for trivial work.** When the task is one or two files with an obvious approach, say so and stop.
2. **Settle open empirical or design forks cheaply first.** Prototype ambiguous choices on a tiny setup per `playbooks/prototype.md` before writing the plan. Ask the user only about research-direction, scope, or compute-budget calls that no cheap run can settle.
3. **Write the plan file.** Open with the research goal or claim, the lifecycle (exploratory vs paper-grade), the phase IDs in dependency order, and the dependency graph (which phases can run in parallel in isolated directories/worktrees, which block others, and which files or datasets each touches). Then write one section per phase, each ending in a checkable state:
   - Dependencies and inputs (exact commit/data/config prerequisites)
   - Files or scripts edited/created
   - Cheap pre-flight check (local toy run, unit test, shape/leakage assertion)
   - Compute budget and confirmation gate (mark explicitly if the phase submits cluster jobs, runs multi-hour sweeps, touches held-out test, or deletes artifacts)
   - Expected outputs and pass predicate (metrics with seed count/spread, equivalence tolerance, saved log/figure paths)
4. **Separate evaluation integrity from implementation.** Pin the evaluation harness and baseline runs in an early blocking phase before method iterations begin, and keep held-out test evaluation in a final gated phase.
5. **Hand back the plan path and stop.** Execution starts only after the user reviews and approves.

**Reply:** the plan path, the phase IDs with dependencies and confirmation-gated steps, estimated compute hotspots, and what remains unproven.
