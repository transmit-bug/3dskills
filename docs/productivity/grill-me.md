## What it does

`grill-me` is a relentless one-question-at-a-time interview to sharpen a plan, decision, or design. It walks the decision tree branch by branch, resolving dependencies until the two of you share one concrete plan, and recommends answers for each question.

Its defining constraint: it produces understanding, not code or files. Reach for [grill-with-docs](./grill-with-docs.md) instead when the session should also record glossary terms and ADRs.

## When to reach for it

You invoke this by typing `/grill-me`, and the agent won't reach for it on its own. Reach for it when a plan feels fuzzy or when you want your own thinking stress-tested before acting.

| Situation | Where to go |
| --- | --- |
| Want a shared document updated as you decide | [grill-with-docs](./grill-with-docs.md) |
| Stress-testing a plan with repo context and glossary | [grill-with-docs](./grill-with-docs.md) |
| One question at a time, no repo changes | `/grill-me` |

## How it works

The skill asks one question per turn, gives its recommended answer, and stops after every question for your answer. It follows the decision tree to its leaves, challenging vague terms and testing edge cases. It uses the `grilling` primitive for question technique and `domain-modeling` when definitions sharpen.

## It's working if

- One question is asked at a time, with a recommended answer.
- The tree is walked to concrete decisions; unresolved branches stay visible as open questions.
- No files were written unless you asked for them.

## Where it fits

`grill-me` is a user-invoked front door to [grilling](./grilling.md), with no repo writes. For modeling work that should end in a signed commitment, continue from the conversation into [engineering-sheet](../modeling/engineering-sheet.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
