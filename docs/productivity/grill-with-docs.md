## What it does

`grill-with-docs` is a relentless interview that also writes down what gets settled: a sharper `GLOSSARY.md`, ADRs in `docs/adr/` for decisions that meet the bar, and a shared plan you can hand to the next step. It loads the repo's existing domain vocabulary and challenges it against your answers.

Its defining constraint: it produces a shared understanding plus durable docs, not code. `GLOSSARY.md` stays vocabulary only; ADRs record hard-to-reverse, surprising, tradeoff decisions; most sessions produce glossary edits and zero ADRs.

## When to reach for it

You invoke this by typing `/grill-with-docs`, and the agent won't reach for it on its own. Reach for it at the start of a modeling effort or any change where the design is not yet settled, or when the repo lacks a clear domain language.

| Situation | Where to go |
| --- | --- |
| No repo writes; pure stress-test | [grill-me](./grill-me.md) |
| Huge effort spanning sessions | [wayfinder](./wayfinder.md) |
| Requirements ready to commit | [engineering-sheet](../modeling/engineering-sheet.md) |

## Prerequisites

[setup-modeling-skills](../modeling/setup-modeling-skills.md) has written `docs/agents/domain.md` (or the repo has its own domain-docs convention). Missing `GLOSSARY.md`/ADRs are created lazily.

## It's working if

- Every settled term is recorded in `GLOSSARY.md` with avoided synonyms where useful.
- ADRs appear only for decisions meeting all three conditions; most sessions add none.
- The conversation ends with a concrete, shared plan and the pointer to the next step.

## Where it fits

`grill-with-docs` is the user-invoked front door to [grilling](./grilling.md) and [domain-modeling](./domain-modeling.md). Its output feeds [engineering-sheet](../modeling/engineering-sheet.md) directly. The [productivity README](../../skills/productivity/README.md) lists the rest.
