### Authoring or modifying a skill

**You own the skill's voice.**

1. Follow the Agent Skills `SKILL.md` format (YAML frontmatter with `name` and a crisp trigger `description` written in the research terms the user would actually say). Use the harness's skill-authoring helper when available.
2. Validate the skill: frontmatter parses cleanly, referenced files exist, cross-skill links resolve, and no deleted skill or playbook names appear.
3. Add or run test checks if the skill includes executable scripts or structural rules; skip if purely subjective.
4. Commit the change cleanly in its own commit rather than mixing it into unrelated experiment code.

When in doubt, delete. Keep only prose that changes a decision. Tell the agent what to do and skip boilerplate justification; explain only when a rule would be misapplied without a reason. Point at structural sources (configs, schemas, scripts) per **principle-encode-lessons-in-structure**. Delegate to other skills by name or path instead of restating them. When you keep hitting a research workflow that no skill covers, propose a new skill.

**Reply:** summary of the skill, key design decisions, validation notes, and commit SHA.
