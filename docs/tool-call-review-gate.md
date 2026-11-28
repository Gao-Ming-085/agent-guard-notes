# Putting a tool-call review gate in front of your model

> A de-identified architecture note: design trade-offs and lessons only. No hostnames, ports, model names, credentials, and no copy-pasteable commands.
>
> 中文版：[在模型前面放一道工具呼叫審查關](在模型前面放一道工具呼叫審查關.md)

## Why intercept in front of the model

Agents call tools, and a tool call is the only place where an agent actually touches the world. Putting the decision about *whether this particular call may go out* **between the agent and the upstream model endpoint** means the policy is written once: every agent wired into this chain is covered automatically, instead of each one re-implementing it — or being trusted to behave.

## The four layers

```
caller (agent runtime)
   ▼
review gate     decides whether this tool call may go out
   ▼
markup filter   strips malformed markup from upstream output so it can't poison later turns
   ▼
local boundary  plaintext traffic accepted from this machine only; everything else refused
   ▼
inference engine runs the model; bound to the machine only, never exposed directly
```

| Layer | Responsible for | Deliberately not responsible for |
|---|---|---|
| Review gate | Policy decision per tool call; on a refusal, replaces that call's result with an explicit "blocked" outcome and records the decision | Content polishing, caller authentication |
| Markup filter | Keeping downstream conversations clean | Policy decisions |
| Local boundary | Restricting where plaintext traffic may originate | Inference |
| Engine | Inference | Being reachable from outside |

The key trade-off: **the gate sits before inference, not after it.** Auditing afterwards tells you what happened but cannot stop it. Refusing up front hands the model a clear "this was blocked" result, and it usually finds another way — the request as a whole still succeeds, which matters a lot for usability.

## The three refusal rules

1. **Undeclared tool** — the model calls a tool that was never declared in this conversation. Cleanest rule of the three; almost no false positives.
2. **A host that came from nowhere** — the call targets a host that never appears anywhere in the conversation. This is the side-channel rule: a model should not connect to a place that nothing in the conversation mentioned.
3. **Content risk scoring** — the call's content is scanned, and a high-risk verdict blocks it.

There is also **self-protection**, on by default: an agent's attempts to operate on the gate itself (repointing it, changing its lifecycle, touching its state or its records) are refused. Otherwise the thing under review could simply switch the review off.

## Four things I actually tripped over

1. **The gate inspects what goes *into* the model, not just network destinations.** While writing a document *about* the gate, my draft contained literal instructions for restarting it and disabling its scanning. The act of writing the document got blocked — three times — because that text landed in the model's context and looked like an attempt to weaken the review. Lesson: when you document a review mechanism, describe it indirectly rather than pasting runnable instructions.

2. **SSRF protection can reject a save silently.** Pointing a provider at an endpoint on carrier-grade private address space got the save quietly refused by the safety check, and the symptom that showed up much later was simply "provider not found." What you actually need to look at is whether the save itself reported a private-address resolution, and whether the deployment allows that origin. These cost the most time because symptom and cause sit two layers apart.

3. **Never register a second provider for the same upstream model id.** Two providers collide in the model catalog, and the result was that the previously working one disappeared entirely while the default setting got repointed at the newly registered one. To try a new endpoint, change the existing provider's address (easy to revert) instead of adding another.

4. **The sandbox model gateway accepts plain chat only.** To verify that tool calls survive the chain end to end you have to bypass that gateway and hit the upstream directly — otherwise you are not testing the path you think you are.

## Three things that mislead you while debugging

- **The filter logs refusals and startup lines only.** An empty request log does not mean no traffic arrived.
- **A 403 from the boundary does not mean the engine is down.** That is usually "plaintext from this machine only" working as designed; check engine health from the machine itself.
- **The credential source drifts with the model config file.** If authentication reads its credential out of a launch config, swapping that config silently changes the credential — while the service still looks healthy.

## In one sentence

Making policy a gate in front of the model is far more reliable than writing it into every agent's system prompt — but the gate has to control both *what it is asked to do* and *what it is allowed to be changed into*, or it is not a gate.
