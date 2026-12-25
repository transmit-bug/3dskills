## What it does

`ask-3d` is the human entry and router for the modeling skills: it names the recommended **main flow**, the on-ramps, and the vocabulary layer, and points to the next skill for the situation. It performs no modeling work itself.

Its defining constraint: the modeling skills own the modeling way; kernel commands belong to the kernel's own skill. There is no repository mode to choose; depth follows the work's claim. The router only points, and user-invoked skills are entered by the user typing `/name`.

## When to reach for it

You invoke this by typing `/ask-3d`, and the agent won't reach for it on its own. Reach for it when you know the outcome you want but not which modeling skill or sequence fits.

| Your situation | Where to start |
| --- | --- |
| Teaching, concept, knowledge example, quick edit, or other informal work | Start from existing source and commands; a `/engineering-sheet` design brief is optional |
| Manufacturing, production, safety/regulatory, signed handoff, or deterministic PASS | `/engineering-sheet` for a formal sheet; `/setup-modeling-skills` only if formal verification fields or a verifier are missing |
| Messy or scattered references | `/ref-intake` |
| Existing, legacy, or as-built model | `/model-intake` |
| Model fails, a check goes red, or a print/fit/read-back is wrong | `/diagnosing-model` |

The full situation table, flow sequence, and vocabulary groups live in the [skill](../../skills/modeling/ask-3d/SKILL.md) and the [bucket README](../../skills/modeling/README.md); this page does not copy them. Do not infer formal delivery from the presence of CAD files or renders.

## It's working if

- It names the next skill or flow step for the user, with its invocation name and the leading word of the situation.
- It never paraphrases a skill without having read that skill's `SKILL.md`, and never sends informal work through formal release gates or claims formal PASS for it.
- It never fires another user-invoked skill from the router.

## Where it fits

`ask-3d` is the human index over the modeling bucket. It sits above every modeling skill in [skills/modeling/README.md](../../skills/modeling/README.md) and replaces having to remember all of them.
