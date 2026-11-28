# Agent tool-call review notes

Architecture notes from running a self-hosted agent inference chain. De-identified: no hostnames, ports, model names, credentials, and no copy-pasteable commands.

| Document | |
|---|---|
| [Putting a tool-call review gate in front of your model](docs/tool-call-review-gate.md) | English |
| [在模型前面放一道工具呼叫審查關](docs/在模型前面放一道工具呼叫審查關.md) | 中文 |

Why put the policy decision in front of the model, how the four layers split responsibility, the three refusal rules, and four lessons from real debugging.

These notes describe what worked in a personal setup, not general advice; component names and the number of layers will differ in your stack. Issues and PRs welcome.
