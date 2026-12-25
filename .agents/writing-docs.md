# Writing docs pages

Every skill in a promoted bucket (`productivity/`, `modeling/`) has a human-facing docs page at `docs/<bucket>/<skill-name>.md`. The page is not the skill and not a copy of `SKILL.md`: it orients one reader around one skill and shows where the skill sits in the system.

When a promoted skill is added, renamed, or changes behaviour, create or re-sync its docs page. A rename moves the file too. Skills in `misc/`, `in-progress/`, and `deprecated/` ship no docs page.

## Page structure

Keep this order, deleting optional sections that do not apply:

1. `## What it does` — one or two plain-language paragraphs; lead with the skill's one-sentence job, then its defining constraint as a declarative sentence.
2. `## When to reach for it` — invocation mode (user-invoked or model-invoked) and the trigger boundary; name the sibling to use instead when confusable.
3. `## Prerequisites` — only when the skill needs a workspace, prior setup, or tooling in place.
4. Free-form middle — one to three short sections in the skill's own vocabulary; surface its leading word.
5. `## Common questions` — observed reader questions in bold with plain answers; omit when nothing real is known.
6. `## It's working if` — checkable signals in the reader's work or trace; omit when vague.
7. `## Where it fits` — role in the flow (chain step, setup, periodic maintenance, standalone) and one or two neighbours.

## Conventions

- Explain the why, not the process; never reproduce the `SKILL.md` steps or template dumps.
- Never name or quote the author; state claims as plain statements about the skill.
- Use the skill's leading words. Link other skills relatively within the repo (`../../skills/<bucket>/<skill>/SKILL.md`).
- Put multi-way branches in a table or list, never a paragraph.
- No install commands on the page; install wording lives in `.agents/install-block.md` and `README.md`.
