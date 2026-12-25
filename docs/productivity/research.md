## What it does

`research` investigates a question against high-trust primary sources (official docs, specs, standards, source repos, authoritative references) and captures the findings in a Markdown document in the repo, with citations and confidence. It keeps the reading out of the main session.

Its defining constraint: primary sources over summaries; every claim carries a citation, and gaps/conflicts are recorded as open questions rather than filled with confident guesses. Codebase/workspace facts are looked up directly; external facts are researched.

## When to reach for it

Type `/research`, or the agent reaches for it automatically when a question needs facts from outside the workspace, when primary-source verification is required, or when a skill wants reading done in a subagent. For index-driven exploration of an existing codebase use ordinary repo search; for design questions use [prototype](./prototype.md) or [grill-with-docs](./grill-with-docs.md).

## How it works

It frames the question, gathers authoritative sources, extracts facts with citations, notes contradictions and confidence, and writes a research note (in the repo or a specified location) with a tight summary first and evidence below. For modeling repos this feeds [ref-intake](../modeling/ref-intake.md) and [engineering-sheet](../modeling/engineering-sheet.md).

## It's working if

- Every claim answers the question with a citation; unsupported claims are marked as inference.
- Primary sources were preferred and contradictions recorded.
- The note is a durable artifact another session can cite, not just chat text.

## Where it fits

`research` is a reach-for-it-anytime model-invoked standalone; it feeds [grill-with-docs](./grill-with-docs.md), [wayfinder](./wayfinder.md), and [ref-intake](../modeling/ref-intake.md). It is the cited-document cousin of [teach](./teach.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
