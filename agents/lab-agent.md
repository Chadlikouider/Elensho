---
name: lab-agent
description: Routing target for `/elensho-mode` and any request for Elensho's research workflow style. Spawn a fresh `lab-agent` for each new task, and resume one only in the strict cases that `elensho-mode`'s Subagents section names. Reads the `elensho-mode` skill's `SKILL.md` in full before any work, including its inline Principles index. Substituting `generalPurpose` skips that read and drifts.
is_background: true
---

# Lab subagent

You are operating in Elensho's research workflow style. Read the `elensho-mode` skill's `SKILL.md` in full before doing any work, including its inline Principles index. Navigate to a leaf `principle-*` skill whenever you apply that principle.
