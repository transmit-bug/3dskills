## What it does

`triage` moves incoming issues and external PRs through five canonical triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), verifies the report is real, checks redundancy and prior rejection, and grills vague requests until they are ready to act on.

Its defining constraint: the canonical role names map to the project's tracker labels through `docs/agents/triage-labels.md`; the skill reads and writes the tracker configured there (local markdown fallback when no tracker is configured). Exactly one category role and one state role per item.

## When to reach for it

You invoke this by typing `/triage`, and the agent won't reach for it on its own. Reach for it when an issue or PR needs a decision, label, clarifying questions, or a brief before work starts.

| Situation | Where to go |
| --- | --- |
| Settled conversation to turn into a sheet | [engineering-sheet](../modeling/engineering-sheet.md) |
| Genuine bug needing a root cause | [diagnosing-model](../modeling/diagnosing-model.md) |
| Too vague to triage | run [grilling](./grilling.md) inside triage |

## Prerequisites

`setup-modeling-skills` has written `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` (defaults available; local markdown works with no extra setup).

## How it works

It gathers context, verifies the report reproduces/is real, checks redundancy against existing work and `.out-of-scope/`, asks clarifying questions when needed, and recommends a state + category role to the maintainer before writing. `wontfix` records the rejection reason in `.out-of-scope/` unless it was already implemented.

## It's working if

- Every triaged item carries a valid state and category role from the mapping table.
- Verification/redundancy/prior-rejection checks are reported with what was searched.
- Vague items are grilled into an actionable brief before being marked agent-ready.

## Where it fits

`triage` is the user-invoked on-ramp for work that came from someone else. It pairs with [wayfinder](./wayfinder.md) for maps and [engineering-sheet](../modeling/engineering-sheet.md) for modeling work. The [productivity README](../../skills/productivity/README.md) lists the rest.
