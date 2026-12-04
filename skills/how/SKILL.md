---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and module placement questions (\"where should this live\", \"which module owns this\"). Explains subsystem architecture, runtime flow, and mental models. Use why for motivation."
disable-model-invocation: true
---

# How

Explore the codebase to answer "how does X work?" questions.

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one Task subagent with `subagent_type: generalPurpose` and `readonly: true` that explores and explains in one pass. Give it the user's question and this brief:

> You are writing a technical explanation for a researcher. Explore the codebase and write an explanation that a researcher unfamiliar with this codebase could read and walk away with a solid mental model. They should understand the code structure and data flow well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
