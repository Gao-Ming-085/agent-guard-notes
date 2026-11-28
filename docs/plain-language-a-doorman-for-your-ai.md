# Plain-language version: put a doorman between your AI and the world

> No technical background needed. The technical version: [Putting a tool-call review gate in front of your model](tool-call-review-gate.md)

## What an AI actually does

When you ask an AI something, most of the time it just talks back. Sometimes it reaches out and *does* something: looks something up, opens a page, reads a file, asks another service for help. Those reach-outs are called **tool calls**.

Here's the important part: **when it reaches out, it really touches the outside world.** A wrong sentence is annoying; a wrong reach-out can send your data somewhere it should never go.

## What we built: a doorman between the AI and the outside

Picture an apartment building. Residents (the AI) can ask the doorman to send things out, but he asks three questions first:

1. **Does this building even have that service?** You ask him to "open the basement machine room" — but this building has no basement machine room. Someone invented a place. Don't send it.
2. **Where did this address come from?** You never once mentioned some address in the whole conversation, and suddenly you want something delivered there. The doorman stops and asks. This is the trick that stops an AI being lured into connecting somewhere it shouldn't.
3. **Does the contents look risky?** He scans it, and if it looks dangerous, it doesn't leave.

When he refuses, he doesn't ruin the whole errand. He says clearly "this one's not allowed," and the AI usually finds another way — the task still gets done.

**Why put the doorman outside instead of teaching every AI to behave?** Rules written into each AI's instruction sheet get remembered today and forgotten tomorrow. A doorman outside the door covers whatever AI you plug in next, and you only write the rules once.

## The doorman must refuse to be replaced

One thing people forget: **the doorman has to refuse requests to remove the doorman.** Otherwise anyone being managed just says "you're fired" and walks out.

We hit this for real. I was writing a document *explaining how the doorman works*, and my draft contained the literal steps for restarting it and switching its checks off. **The act of writing the document got blocked — three times** — because those words reached the AI's eyes and looked like someone trying to disable the doorman.

Lesson: when you write about a mechanism like this, **describe** it. Don't paste steps someone could run.

## Four lessons, in everyday terms

1. **The doorman looks at what you hand him, not only where it's going.** That blocked-three-times story is exactly this: he checks the contents, not just the address.

2. **Some refusals are silent, and those cost the most time.** We configured a new destination and the system quietly refused to save it, right then. The symptom — "can't find that destination" — showed up much later, so we investigated the wrong thing for a long time. Lesson: after changing a setting, confirm it actually saved. Don't trust the absence of an error.

3. **Don't register the same thing twice.** We wanted to test a new destination, so we added a second entry. The two entries fought each other and **the one that had been working disappeared completely** — for a while nothing worked at all. The right move: edit the address on the entry you already have (change it back if it fails), don't add another.

4. **Test on the real road.** Once we tested through a side lane and everything looked fine, while the actual road was broken — because the side lane has looser rules. If you want to know whether the AI can really reach out, test along the real path.

## Four things that fool you when something breaks

- **An empty log doesn't mean nobody came.** The doorman only writes down refusals, not the ones that passed. No record ≠ nothing happened.
- **Being stopped at the door doesn't mean nobody's home.** Outside connections getting refused is *the design* (only the machine itself may connect), not a failure. To check whether things are running inside, ask from inside the machine.
- **The key to the lock follows a file around.** If the lock reads its settings from a file, swapping that file silently changes the lock — while everything still looks healthy.
- **Right now this door is protected only by "outsiders can't reach it," with no ID check.** That's a temporary trade-off, not something we'd keep — which is exactly why this document doesn't go into details.

## In one sentence

**Rules inside the AI's head get forgotten; rules built into the door it must pass to get out actually hold.** And that door has to be able to refuse someone tearing it down — otherwise it isn't a door.
