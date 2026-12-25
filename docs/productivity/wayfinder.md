## What it does

`wayfinder` plans a huge effort (bigger than one agent session can hold) as a shared **map** of decision tickets, not an implementation plan. Every ticket asks a question; the map is finished when nothing is left to decide before building.

Its defining constraint: **plan, don't do**. Tickets are decision tickets (`research`, `prototype`, `grilling`, `task`); a cleared map hands off to the next step rather than continuing into the build.

## When to reach for it

You invoke this by typing `/wayfinder`, and the agent won't reach for it on its own. Reach for it when an effort is too large or foggy for one session and decisions are still open.

| Situation | Where to go |
| --- | --- |
| Idea already small enough for one session | [grill-with-docs](./grill-with-docs.md) -> [engineering-sheet](../modeling/engineering-sheet.md) |
| The map has cleared | [engineering-sheet](../modeling/engineering-sheet.md), then [to-tickets](./to-tickets.md) |
| A ticket needs cited facts | [research](./research.md) subagent |
| A ticket needs concrete exploration | [prototype](./prototype.md) |

## Prerequisites

`setup-modeling-skills` writes `docs/agents/issue-tracker.md` with the "Wayfinding operations" section and the tracker profile; with none configured, wayfinder falls back to local markdown under `.scratch/<effort>/`.

## How it works

It maps the destination, frontier decisions, and fog of war; files child decision tickets with blocking edges; resolves the frontier one ticket at a time using [grilling](./grilling.md), [research](./research.md), [prototype](./prototype.md), or a task; records decisions in ticket answers and gists them on the map. The Notes section is never permission to execute work; `wayfinder:task` that looks like a build slice is mistyped.

## It's working if

- Every ticket asks a decision question and the map links each resolved decision to one ticket.
- No product code/geometry was built from the map; cleared maps hand off cleanly.
- Map Notes do not silently grant execution permission.

## Where it fits

`wayfinder` is the user-invoked situational on-ramp for work too big for one session. It rejoins at [engineering-sheet](../modeling/engineering-sheet.md) and [to-tickets](./to-tickets.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
