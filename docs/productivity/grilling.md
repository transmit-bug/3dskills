## What it does

`grilling` is the interview primitive: the single source of truth for how to interrogate a plan, decision, or idea one question at a time until the two of you share understanding. Other skills call it instead of reinventing the technique.

Its defining constraint: it is a **primitive**, not a scheduled step. It asks one question per turn with a recommended answer, walks the decision tree to its leaves, and waits for shared understanding before stopping.

## When to reach for it

Type `/grilling`, or the agent reaches for it automatically when a skill needs to stress-test a decision or the user asks to be grilled about a plan. Its user-invoked front doors are [grill-me](./grill-me.md) and [grill-with-docs](./grill-with-docs.md).

## The confirmation gate

The skill is finished only when the user confirms the understanding is shared — not when the frontier empties or a question count is hit. It challenges fuzzy terms, tests boundary cases, surfaces assumptions, and offers a recommended answer for each question. It never starts acting on the plan before the user says so.

## It's working if

- Questions come one at a time, each with a recommendation and a stopping point.
- Edge cases and vague words are challenged rather than smoothed over.
- No build or file edit starts before explicit confirmation.

## Where it fits

`grilling` is the vocabulary layer's interview engine, driven by [grill-me](./grill-me.md), [grill-with-docs](./grill-with-docs.md), [wayfinder](./wayfinder.md), [triage](./triage.md), and [improve-model-architecture](../modeling/improve-model-architecture.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
