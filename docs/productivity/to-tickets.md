## What it does

`to-tickets` breaks a plan, spec, or the current conversation into **tracer-bullet tickets**: vertical slices that each deliver end-to-end behaviour and declare the tickets that block them. It checks dependency order, pre-factors when that makes slices simpler, quizzes you on scope, and publishes to the configured tracker.

Its defining constraint: every slice is **vertical** and testable end-to-end; each ticket names what it builds and why it is a slice, its blocking edges, and acceptance criteria that fail at the base state by construction. It avoids layer-by-layer horizontal splits.

## When to reach for it

You invoke this by typing `/to-tickets`, and the agent won't reach for it on its own. Reach for it after an approved [engineering-sheet](../modeling/engineering-sheet.md) or a settled conversation when the work is too big for one session.

| Situation | Where to go |
| --- | --- |
| Requirements not settled yet | [grill-with-docs](./grill-with-docs.md) -> [engineering-sheet](../modeling/engineering-sheet.md) |
| Whole change fits in one session | skip tickets, use [build-verify](../modeling/build-verify.md) |
| Huge foggy effort | [wayfinder](./wayfinder.md) first |

## Prerequisites

`setup-modeling-skills` has written `docs/agents/issue-tracker.md` (and `triage-labels.md` when triage is used). Local markdown under `.scratch/<feature-slug>/issues/NN-<slug>.md` works with no extra setup.

## It's working if

- Slices are vertical, independently verifiable, and ordered by their blocking edges.
- Each acceptance criterion names an observable that fails before the slice lands.
- Tickets are published in dependency order to the configured tracker with blocking links.

## Where it fits

`to-tickets` is the user-invoked slicing step between [engineering-sheet](../modeling/engineering-sheet.md) / [wayfinder](./wayfinder.md) and [build-verify](../modeling/build-verify.md). Its output is the slice queue. The [productivity README](../../skills/productivity/README.md) lists the rest.
