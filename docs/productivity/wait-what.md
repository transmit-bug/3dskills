## What it does

`wait-what` is a one-line reset: the last message did not land, so re-pitch it in simpler, concrete language. It stops an explanation spiral and asks for the point in plain words.

Its defining constraint: it repairs one message after the fact. The durable fix is shared vocabulary agreed beforehand, which is [grill-with-docs](./grill-with-docs.md) + [domain-modeling](./domain-modeling.md).

## When to reach for it

You invoke this by typing `/wait-what`, and the agent won't reach for it on its own. Use it at any point in any conversation, inside any skill, when a message was too dense, too abstract, or simply missed.

## How it works

The agent re-pitches the last message from scratch: shorter, concrete, no jargon the user has not agreed to. It does not defend the old wording or repeat it louder. If the confusion is a missing project term, it points to the glossary or records the gap for `domain-modeling`.

## It's working if

- The re-pitch is meaningfully simpler and concrete, with the key point first.
- The agent does not derail into apologies or meta-discussion.
- Repeated confusion triggers a glossary update instead of more rephrasing.

## Where it fits

`wait-what` is a reach-for-it-anytime communication repair, sitting beside [grilling](./grilling.md) and [domain-modeling](./domain-modeling.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
