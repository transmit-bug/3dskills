## What it does

`ref-intake` turns scattered modeling references — drawings, specs, datasheets, standards, measurements, images — into the workspace **evidence register**. It copies files into `ref/` without touching originals, indexes every entry with source/version/authority/constraints, extracts each used value with an exact file/page/table location and units, and surfaces conflicts and gaps as open questions.

Its defining constraint: references are primary sources, not conversation context. Nothing the model depends on may live only in a chat message or an unlocated page.

## When to reach for it

You invoke this by typing `/ref-intake`, and the agent won't reach for it on its own. Reach for it before [engineering-sheet](./engineering-sheet.md) when references are messy, incomplete, conflicting, binary (PDFs/drawings/images), or scattered across the repo.

## Prerequisites

[setup-modeling-skills](./setup-modeling-skills.md) has created the modeling config and `ref/`; if the issue tracker is missing, local markdown under `.scratch/<feature-slug>/` is used.

## Authority and conflicts

Each reference gets an **authority** entry set by the project's intent (for example customer drawing vs supplier datasheet vs standard vs measured as-built, and as-designed vs as-built). The ordering is proposed and confirmed by the user. Arithmetic mismatches, document-vs-model contradictions, stale revisions, and unit/frame mismatches become conflicts with both sides and sources; each becomes an open question for the sheet. Missing or unreadable values become gaps.

## It's working if

- Every `ref/` file is indexed with source, version/date, authority, and what it constrains; originals are untouched.
- Every dimension/load/threshold the build uses cites `ref/` file + location in the extraction record.
- Units, scale, coordinate frame, and projection convention are explicit.
- Conflicts and gaps are open questions, not silently chosen values.

## Where it fits

`ref-intake` is an on-ramp before [engineering-sheet](./engineering-sheet.md). [model-intake](./model-intake.md) handles existing geometry; `ref-intake` handles the external evidence. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
