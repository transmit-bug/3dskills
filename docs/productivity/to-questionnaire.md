## What it does

`to-questionnaire` turns decisions you cannot answer yourself into a structured questionnaire for someone else (a stakeholder, supplier, tester, or customer). Each question is concrete, anchored to the decision it unblocks, and paired with the context needed to answer well.

Its defining constraint: it writes for a respondent who has **not** seen the conversation. The questionnaire collects the answers, not your own guesses; unanswerable questions become open questions rather than invented defaults.

## When to reach for it

You invoke this by typing `/to-questionnaire`, and the agent won't reach for it on its own. Reach for it when requirements need facts from outside the session — vendor measurements, tolerances, process limits, budget, test conditions, or user preferences.

| Situation | Where to go |
| --- | --- |
| Answers live with the person you are talking to | [grill-me](./grill-me.md) |
| Answers should be recorded in repo docs | [grill-with-docs](./grill-with-docs.md) |
| Ready to commit requirements once answered | [engineering-sheet](../modeling/engineering-sheet.md) |

## How it works

It lists the decisions that are blocked on missing facts, then writes one question per unknown with the options, units, and context needed to answer. It notes why each answer is needed and how replies will be fed back into the plan or sheet. Answers that contradict references become conflicts/open questions.

## It's working if

- Every question maps to a concrete blocked decision and is answerable without the chat history.
- Units/options are stated; no question hides behind vague wording.
- Returned answers are fed back into the next grilling round or [engineering-sheet](../modeling/engineering-sheet.md).

## Where it fits

`to-questionnaire` is the outbound twin of [grill-me](./grill-me.md): grilling gets answers from you; this gets them from someone else. It pairs with [grill-with-docs](./grill-with-docs.md) and [engineering-sheet](../modeling/engineering-sheet.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
