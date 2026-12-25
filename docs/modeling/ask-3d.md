## What it does

`ask-3d` is the router for the modeling skills: it names the modeling flows, on-ramps, and vocabulary layer and tells you which one fits your situation.

Its defining constraint: the modeling skills own the modeling way; kernel commands belong to the kernel's own skill. The router routes between skills, it performs no work itself.

## When to reach for it

You invoke this by typing `/ask-3d`, and the agent won't reach for it on its own. Reach for it when you know the outcome you want but not which modeling skill or sequence to use, or when you need to see the whole system at once.

| Your situation | Where to go |
| --- | --- |
| First time in a modeling repo | `/setup-modeling-skills` then `/ask-3d` again |
| Messy references | `/ref-intake` |
| Existing or legacy model | `/model-intake` |
| Ready to commit requirements | `/engineering-sheet` |

## The map

- **Main flow**: `/setup-modeling-skills` -> gather material (`/ref-intake`, `/model-intake`, `/research`, `/prototype`, grilling) -> `/engineering-sheet` -> `/build-verify` slices -> `/model-review` -> `/deliver-model`.
- **On-ramps**: messy references, existing/legacy models, hard failures (`/diagnosing-model`), huge foggy efforts (`/wayfinder`).
- **Vocabulary layer**: `/model-verification`, `/model-design`, `/tolerance-stack`, `/manufacturing-checks`, `/physics-verification`, `/domain-modeling`.

## It's working if

- It points at one concrete skill or ordered flow and names the leading word of the situation.
- It never paraphrases a skill without having read that skill's `SKILL.md`.
- It refuses to route pure code work to a modeling skill.

## Where it fits

`ask-3d` is the human index over the modeling bucket. It sits above every modeling skill in [skills/modeling/README.md](../../skills/modeling/README.md) and replaces having to remember all of them.
