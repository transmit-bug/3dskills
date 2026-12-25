## What it does

`handoff` compacts the current conversation into a handoff document another session or agent can pick up from: current state, decisions made, open questions, and exact file/evidence paths. It lets a long or context-heavy session continue elsewhere without losing the working thread.

Its defining constraint: the handoff document is for another agent, not a human report. It carries what the next session needs to act — pointers, decisions, constraints, next steps — and drops narration that only mattered to the finished session.

## When to reach for it

You invoke this by typing `/handoff`, and the agent won't reach for it on its own. Reach for it when filling a context window, switching harnesses or directories, or ending a session mid-effort with unfinished work.

| Situation | Where to go |
| --- | --- |
| Same session, want to compress context | `/compact` (harness feature) |
| End of a verified slice / delivery | [deliver-model](../modeling/deliver-model.md) |
| A forgeable prototype to hand back later | [prototype](./prototype.md) |

## How it works

It writes a handoff document (or the user's chosen location) with the task, settled decisions, artifacts, unresolved questions, exact commands, and next action. It treats file paths and evidence pointers as first-class; claims without evidence are marked open. For modeling repos it points at `docs/agents/modeling.md`, the engineering sheet, report, and renders rather than restating them.

## It's working if

- The next session can resume without re-reading the old conversation.
- Every referenced artifact/decision path exists or is marked missing.
- Open questions and next actions are explicit; nothing decided is falsely marked settled.

## Where it fits

`handoff` is a reach-for-it-anytime standalone between sessions. Its closest neighbour is [prototype](./prototype.md) (leaving work in a directory you will return to). The [productivity README](../../skills/productivity/README.md) lists the rest.
