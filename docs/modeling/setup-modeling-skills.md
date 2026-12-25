## What it does

`setup-modeling-skills` optionally records the per-repo context modeling skills read: existing model sources and commands, reference locations, units, and kernel tools. Formal verification fields — artifact profile, deterministic verifier, report/renders paths, tolerances, deliverable contract — are filled only when the work needs formal acceptance. Project config docs are optional.

Setup is a prompt-driven recording step that splits writes by commitment. Observed facts — `docs/agents/modeling.md` holding only what exists or was chosen — are presented as a short concrete draft and written after a one-word confirmation. Commitments — creating a formal verifier, copying references into a new directory, writing tracker/triage/domain docs, or editing `AGENTS.md`/`CLAUDE.md` — each need their own explicit confirmation. A fresh repo with nothing to record gets no placeholder config and no confirmation prompt: setup says it has nothing to record yet and routes to the next skill. Without confirmation it writes nothing; an unanswered confirmation is a pending state, not a completed setup.

## When to reach for it

You invoke this by typing `/setup-modeling-skills`, and the agent won't reach for it on its own. Setup is optional and not required before modeling. Reach for it when you want the repo context recorded once, when formal verification needs a profile or verifier, or when project config docs are missing and you want tracked work. On a brand-new repo with no sources or commands yet, setup has nothing to record; start with `/engineering-sheet`.

## What it records

- **Shared context:** existing model source(s), build/regenerate command, existing check/verify command, reference locations and index, units, and kernel/tool version. Informal work can leave formal fields out.
- **References:** existing homes such as `knowledge/`, `docs/`, or `ref/` are indexed in place; a reference directory is created or copied into only when needed. See [ref-intake](./ref-intake.md) for intake rules.
- **Formal verification:** when formal acceptance is needed, setup records the artifact profile, truth artifact, kernel skill, verifier, report/renders paths, tolerances, deliverable contract, and process context. It reuses an existing verify command instead of creating a second verifier. The [model-verification](./model-verification.md) contract owns the report, checks, profiles, and kernel adapter; setup proves the loop by making it red on a seeded defect without overwriting green evidence, then green on the restored source.
- **Project config docs:** issue tracker, triage labels, and domain docs are written only after confirmation and only when the workflow needs tracked work.

## It's working if

- Either observed context was written after a one-word confirmation (or recorded defaults/automation authorization), or the survey found nothing to record and setup wrote nothing and routed to the next skill; an unanswered confirmation stays pending and is not reported as complete.
- `docs/agents/modeling.md` records existing sources, commands, reference locations, and units; formal fields are filled only when needed; a placeholder-only seed is never written on a fresh repo.
- If formal verification was requested, a reused or created verifier has produced a report and renders, went red on a seeded defect without overwriting green evidence, and passes on the default source.
- No verifier, reference copy, or config doc was created without a reason and its own explicit confirmation.

## Where it fits

`setup-modeling-skills` is an optional configuration step beside the modeling flow. Its consumers are [engineering-sheet](./engineering-sheet.md), [build-verify](./build-verify.md), and [model-verification](./model-verification.md); the [modeling bucket README](../../skills/modeling/README.md) lists the full set.
