## What it does

`retro` runs a retrospective on a session that was harder than it should have been and turns friction into durable environment improvements: new checks, hooks, or standards, proposed one at a time for you to accept. It edits nothing until you choose.

Its defining constraint: `retro` proposes, the human disposes. Rules belong where they have room to apply (the review or verification step), not in always-loaded instructions; a smooth session has little to teach.

## When to reach for it

You invoke this by typing `/retro`, and the agent won't reach for it on its own. Reach for it after a difficult session (long searches, avoidable mistakes, missing information) or after a modeling delivery where verification missed a failure mode.

| Situation | Where to go |
| --- | --- |
| Want a verdict on a build/model | [model-review](../modeling/model-review.md) |
| Want structural deepening of a model | [improve-model-architecture](../modeling/improve-model-architecture.md) |
| Want the environment improved | `/retro` |

## How it works

It reads the session history (the failures, dead ends, wasted time) and proposes concrete improvements: a verifier check/fixture for a failure that slipped through, a documentation pointer for information you could not find, a template/instruction fix. Each candidate is shown with evidence; accepted ones are applied/recorded; rejected ones are dropped.

## It's working if

- Proposals cite a specific failure from the session and the check/rule that would have caught it.
- Nothing is applied before the user accepts; rejected candidates are dropped.
- Accepted rules land at the point that enforces them (verifier/sheet/review), not as ambient prose.

## Where it fits

`retro` is the learning loop that tunes [engineering-sheet](../modeling/engineering-sheet.md), [build-verify](../modeling/build-verify.md), and [model-review](../modeling/model-review.md). [improve-model-architecture](../modeling/improve-model-architecture.md) handles structural model improvements. The [productivity README](../../skills/productivity/README.md) lists the rest.
