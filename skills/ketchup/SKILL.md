---
name: ketchup
description: "Catch up on what changed in this chat since your last message (experiments run, metrics, plots, bugs found) in plain words, and list every decision waiting on you so you can decide from the reply alone. Use for /ketchup."
disable-model-invocation: true
---

# Ketchup

Catch the user up on what changed in this chat since their last message before `/ketchup`, and lay out every decision waiting on them so they can decide from this reply alone. Notifications and subagent results are not user messages. Assume the user remembers their last message and nothing after it.

Use [`/bro`](../bro/SKILL.md)'s voice, not its task: plain words, short sentences, no jargon, like one labmate catching up another. Say what changed for the research, not every command you ran. Leave out raw hashes, full paths, and long logs unless the user needs one to decide. Name each experiment, branch, or job by a label the user recognizes.

## Gather what changed

Keep this turn read-only. Make visuals only from data you already have: do not edit code, launch jobs, or delete files. Collect your work since the user's last message, subagent reports, job statuses, and saved logs/plots. Cross-check every metric you show against the actual log or output file, and say plainly if you corrected an earlier number.

An action item is a call only the user can make: approving an expensive GPU/SLURM run, deleting checkpoints/results, changing an evaluation protocol or split, choosing between research directions, or unlocking the held-out test split. Include any item still waiting from earlier turns. Work you can cheaply do yourself is not an action item. Never invent a call to fill space.

For each waiting call, collect the exact target (experiment, config, job, or draft section), what it changes or tests, the evidence behind your recommendation, its cost/risk (compute hours, invalidated results, or "low risk"), and your recommendation. Write "unknown" for any needed fact you do not have.

## Write the reply

Spend words on the decisions, not the blow-by-blow story. Keep what happened under 100 words (excluding figures), shorter when less happened. Leave out work that changed no result or code. Give each waiting item about 30 words, and never compress or omit items to fit a word count: the reply alone must be enough to decide.

Open with one short sentence stating what waits on the user, or saying nothing does. If nothing changed and nothing waits, say so and stop.

Next, show what happened, visuals first. Embed any plots or figures produced during the work inline, then any small diagram that clarifies a change. Summarize in one short bullet per thing the user asked for: what came of it (with key numbers and spread if measured) and whether it is done, running, failed, or unchecked. Name any silent bug found and fixed along the way. Never mark something done if it still waits on the user, and do not repeat what the action items cover. Under the summary, add at most three short lines that change what the user knows or needs to do, then one line naming any cheap local work left that you can finish yourself.

Finally, list the waiting action items. State the decision the user owns (approve job, pick method, change protocol, delete artifacts) and give your recommendation. When multiple items share one call, state the call and recommendation once, then list each item riskiest first with its evidence and cost/risk. For a choice between options, state each option's gain, cost/limitation, and current status.

## Visuals

Embed real plots, curves, or figures produced by the runs inline when available. Use a Mermaid diagram only when showing how parts connect (pipeline stages, dependency graph, before/after data flow), keeping it to at most six short boxes. Never draw a status list or action-item list as a diagram, never repeat the same fact across text and visual, and never invent a number or plot you did not compute from real logs.
