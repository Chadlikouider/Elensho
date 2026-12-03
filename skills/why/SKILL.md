---
name: why
description: "Trace why experiment code, a hyperparameter, a baseline config, a C++/PyTorch workaround, or an architectural choice exists. Reads git history, configs, decision logs, and lab/paper notes, separating cited facts from inference. Use for /why, 'why does X work this way', 'where did this threshold come from', or postmortems. Use /how for current runtime behavior."
disable-model-invocation: true
---

# Why

Answer from the record, not by guessing from current code alone: read git commits (`git log -S` / `git log -L` / `git blame`), config diffs, `decisions.tsv` trails, experiment logs, and repo/paper notes that introduced the target and each later change.

Cite what the commits, logs, or notes actually record (commit SHA, file path, timestamp, measured result), mark every inference of your own explicitly as an inference, and state plainly what the record does not answer.
