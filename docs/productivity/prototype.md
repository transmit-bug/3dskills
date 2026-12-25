## What it does

`prototype` builds a throwaway prototype to answer one concrete design question you cannot settle by talking: a minimal script, mock, state machine, geometry variant, or visual experiment. The prototype is preserved as a primary source; main keeps only the validated answer.

Its defining constraint: a prototype is evidence for one question, not a first draft of the product. It lives on a throwaway branch/directory marked `prototype/<name>`, out of main, and is never merged.

## When to reach for it

Type `/prototype`, or the agent reaches for it automatically when a design question needs concrete exploration (dimensions you cannot picture, a mechanism that may bind, a visual direction, a risky algorithm). If the design is already settled, go to [build-verify](../modeling/build-verify.md); if something built is broken, go to [diagnosing-model](../modeling/diagnosing-model.md).

## How it works

It states the question the prototype will answer, builds the smallest runnable artifact, shows you the result, and settles the question in one line. The validated answer folds into the plan/engineering sheet; the prototype stays accessible on its branch/directory with a context pointer; the verdict and question are recorded.

## It's working if

- The question is explicit and the prototype is the cheapest thing that answers it.
- The answer is recorded permanently; the prototype is captured, marked throwaway, and never merged.
- Main/the deliverable keeps only the validated decision.

## Where it fits

`prototype` sits between [grill-me](./grill-me.md) / [grill-with-docs](./grill-with-docs.md) (grillable questions) and [engineering-sheet](../modeling/engineering-sheet.md) (unanswerable ones come here). [wayfinder](./wayfinder.md) schedules it for prototype decision tickets. The [productivity README](../../skills/productivity/README.md) lists the rest.
