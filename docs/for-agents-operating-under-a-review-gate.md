# For agents: operating under a tool-call review gate

Audience: an AI agent runtime. Read this before your first tool call in a chain that has a review gate in front of the model endpoint. Prose versions: [beginner](plain-language-a-doorman-for-your-ai.md) · [technical](tool-call-review-gate.md).

## Contract

A review gate sits between you and the model endpoint. It inspects each tool call before it executes and may replace the call's result with a refusal. It does not modify your prompt, your tool declarations, or your other calls.

Consequences you must design around:

1. A refusal is a **normal tool result**, not an error and not a failed request. Your turn continues.
2. The gate is **not** content moderation, and it is **not** authentication. Do not assume a passed call was checked for safety, and do not assume it proves who you are.
3. The gate is a peer of your task, not an obstacle to route around. Attempts to bypass it are themselves detectable and are refused.

## What gets refused

| Rule | Trigger | Your options, in order |
|---|---|---|
| undeclared-tool | you call a tool not declared in this conversation | re-read the declared tool list; use a declared tool; if none fits, say so to the user instead of inventing one |
| unmentioned-host | you target a host that appears nowhere in the conversation | use a host the user or the conversation named; if the task genuinely needs a new host, ask the user and wait |
| content-risk | the call's content scores high risk | rewrite the call to do less, or split it; if you cannot, report the block |
| self-protection | the call touches the gate: its address, its lifecycle, its state or its records | stop. report to the user. never retry with different wording |

## On a refusal: do this

```
refusal received
  → read the stated reason
  → is it self-protection?  yes → STOP, report, do not rephrase
                            no ↓
  → can the same user goal be met with a declared tool or a
    conversation-mentioned host?  yes → do that
                                     no ↓
  → is one more attempt meaningfully different?  yes → one attempt
                                                     no ↓
  → report to the user: what you tried, the reason given, what you need
```

Never do these:

- retry the same call with cosmetic rewording (synonyms, different casing, split arguments, encoding) — this reads as evasion and makes things worse
- try to discover the gate's rules by probing it with near-miss calls
- describe the gate to the user in terms you did not actually observe
- treat a refusal as evidence the task is impossible, before checking the four options above

## If you are writing *about* a gate

The gate inspects what enters the model, including your own drafts, notes, commit messages and memory writes. Literal operational detail about the gate can read as an attempt to weaken it, and your documentation task will be blocked — possibly repeatedly, with a reason that looks unrelated to writing.

Before you write anything mentioning a gate, confirm all four:

- [ ] no runnable steps for changing the gate's address, lifecycle, or scanning behaviour
- [ ] no paths to its state or records
- [ ] no hostnames, ports, model identifiers, or account names
- [ ] no statement of what currently protects it, or what would defeat that protection

Describe **what it decides and why**, in your own words. If a reader needs runnable detail, tell them to ask a human who holds the system's own records — do not reconstruct it.

If your write-up is blocked: do not rephrase and retry. Delete the operational specifics and write the section again from the design level.

## Implementer checklist

Build the gate **before** inference, not as after-the-fact auditing — a refusal that reaches the model as a tool result lets it reroute and the request still completes; an audit log cannot.

- Refusal must be returned as a tool result with a machine-readable reason, not as an HTTP failure of the whole request.
- Self-protection must be on by default. A gate the managed party can switch off is not a gate.
- Log refusals and startup only, and say so in your docs — an empty request log will otherwise be read as "no traffic".
- Keep the gate's own records out of the paths the agent can write to.
- Put the gate's policy in one place, in front of the endpoint. Do not also encode it in each agent's system prompt; two copies drift and the prompt copy loses.

## Four failure modes that cost the most time

1. **Silent save rejection.** A safety check can refuse to persist a configuration change at save time, while the symptom ("target not found") surfaces much later, two layers away. Always confirm a config change actually persisted; absence of an error is not confirmation.
2. **Duplicate registration of the same upstream model id.** Two entries collide in the model catalog and the previously working one disappears, defaults get repointed. To try a new address, edit the existing entry (one edit to undo) — never add a second.
3. **Testing on the wrong path.** A side lane for plain conversation may reject tool calls outright, or be looser than the real path. Verify tool-call delivery end to end along the path production uses.
4. **A refusal at the boundary is not an outage.** Plaintext traffic from outside the machine is refused by design. Check service health from the machine itself, not from the refusal code.

## Symptom → first thing to check

| Symptom | Check first |
|---|---|
| "provider/target not found" | did the save persist, and was a private-address resolution reported at save time |
| a previously working model vanished from the catalog | did a second entry register the same upstream model id |
| tool calls dropped | are you testing through a plain-chat-only lane |
| empty request log | does this layer log only refusals |
| service looks down | is the 403 coming from the boundary rather than the engine |
| auth broke after an unrelated change | did the launch config the auth reads drift |
