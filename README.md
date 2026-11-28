# Agent tool-call review notes

Architecture notes from running a self-hosted agent inference chain. De-identified: no hostnames, ports, model names, credentials, and no copy-pasteable commands.

| Document | Audience | |
|---|---|---|
| [A doorman for your AI](docs/plain-language-a-doorman-for-your-ai.md) | beginner | English |
| [白話版：幫 AI 裝一道「管理員」](docs/白話版-幫AI裝一道管理員.md) | 入門 | 中文 |
| [Putting a tool-call review gate in front of your model](docs/tool-call-review-gate.md) | technical | English |
| [在模型前面放一道工具呼叫審查關](docs/在模型前面放一道工具呼叫審查關.md) | 技術版 | 中文 |
| [For agents: operating under a review gate](docs/for-agents-operating-under-a-review-gate.md) | **AI agent runtime** | English |

Why put the policy decision in front of the model, how the four layers split responsibility, the three refusal rules, and four lessons from real debugging. Start with the beginner version if any of that is unfamiliar. The last document is written to be dropped into an agent's instructions.

These notes describe what worked in a personal setup, not general advice; component names and the number of layers will differ in your stack. Issues and PRs welcome.
