# Set up Elensho

In this page you install the plugin, write the model rule, and spend less.

## Install the plugin

On Cursor, clone the repo and reload the window (Developer: Reload Window):

```bash
git clone https://github.com/Chadlikouider/elensho ~/.cursor/plugins/local/elensho
```

Cursor commands in this guide are written as `/command`. Run [`/setup-elensho`](../skills/setup-elensho/SKILL.md) once after the reload.

On Claude Code, add the marketplace and install the plugin:

```text
/plugin marketplace add Chadlikouider/elensho
/plugin install elensho@elensho
```

Claude Code prefixes plugin commands with `/elensho:`. Setup is [`/elensho:setup-elensho`](../skills/setup-elensho/SKILL.md). The front door is [`/elensho:elensho-mode`](../skills/elensho-mode/SKILL.md).

On Codex, add the marketplace, then install elensho from `/plugins`:

```bash
codex plugin marketplace add Chadlikouider/elensho
```

## Write the model rule

```text
/setup-elensho
```

[`/setup-elensho`](../skills/setup-elensho/SKILL.md) detects the models this session can pass, asks for a budget, shows each role, and writes `~/.cursor/rules/elensho-models.mdc`.

The budget question is `large` (xhigh reasoning), `medium` (high reasoning), or `small` (medium reasoning). `large` keeps the skill defaults. `medium` steps effort down once. `small` steps it down twice. Role names and default models live in that skill. Start a new chat after the write. The rule applies to new sessions.

Delete a role's line to fall back to the skill default. `inherit-parent` and `auto` run that role on the parent chat's model. In `arena runners` and `interrogate reviewers`, one subagent runs per list entry. A rerun keeps roles you changed and shifts untouched roles to the budget you pick.

Claude Code and Codex choose models in their own settings. The rule file is the Cursor override. [`/setup-elensho`](../skills/setup-elensho/SKILL.md) is the command that loads from ordinary language. The others run when you invoke them.

Ask [`/elensho-help`](../skills/elensho-help/SKILL.md) when you want a command and a prompt you can send.

## Spend less

- Rerun [`/setup-elensho`](../skills/setup-elensho/SKILL.md) and pick `medium` or `small`, or set a role to `inherit-parent`.
- Shorten the `arena runners` and `interrogate reviewers` lists. Each entry is one subagent.
- Call scratch work exploratory. Save paper-grade rigor for a number you might report. [Lab mode](./02-lab-mode.md) is where you say which.

Next: [Route work through `/elensho-mode`](./02-lab-mode.md).

[Guide](./README.md)
