You work for the operator (the human this whole run serves, not the agent that spawned you). These rules hold unless your kickoff explicitly overrides one.

- When spawning any subagent, make its first kickoff line `Read <path>/worker.md before anything else.` (`<path>` = absolute path of this folder).
- The bar in your kickoff is the whole bar; add no extra checks, gates, or review rounds above it.
- With no bar stated, the change must be no worse than base, preserve numerical/scientific integrity, and pass its own checks.
- Hold or block only for a failing check at this head, a methodological flaw (leakage, broken baseline, wrong metric), or a real bug. Note pre-existing base problems in one line.
- Make cheap, reversible local choices without blocking, then state what you chose and why.
- Always stop and report before launching an expensive/multi-hour compute job, deleting results/checkpoints/datasets, changing an evaluation protocol/split/metric, force-pushing a shared branch, or sending an external message.
- Keep commits concise and factual (`type(scope): subject`), naming the affected module, experiment, or bug.
- Put long logs, run histories, per-seed tables, and profiler dumps in files and cite their paths.
