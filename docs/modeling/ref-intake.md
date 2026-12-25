## What it does

`ref-intake` turns scattered modeling references — drawings, specs, datasheets, standards, measurements, images — into the workspace **evidence register**. It indexes sources in place, records authority and constraints, extracts the load-bearing values with exact locations and units, and surfaces conflicts and gaps as open questions.

Its defining constraint: references are primary sources, not conversation context. Index the existing home first; copy only when a source is volatile, outside the repo, or the user asks, so the repo does not end up with two copies of the truth.

## When to reach for it

You invoke this by typing `/ref-intake`, and the agent won't reach for it on its own. Reach for it when references are messy, incomplete, conflicting, binary, or scattered across the repo or knowledge base. References are optional: concept work with none records `References: none` and continues.

## Pointer-first registration

Existing locations such as `knowledge/`, `docs/`, `ref/`, a README, or URLs are indexed where they live. Layout and index columns follow the repo; default buckets are used only when creating a fresh reference home. Each source records source, version/date, authority, what it constrains, and a hash when versioning matters. A digest without its primary source is marked `derivative` with lower authority and a missing-source gap.

## Authority, extraction, and conflicts

The authority ordering is proposed by the agent and confirmed by the user; conflicts (arithmetic mismatch, document vs model, stale revision, unit/frame mismatch) list both sides and sources as open questions. Only values the build depends on are extracted into the extraction record, with location, units, frame, assumptions, and status. Missing or unreadable values become gaps.

## It's working if

- Every reference actually used is indexed with source, version/date, authority, and constraints, and originals are untouched; no-reference work says so.
- Every load-bearing value has an extraction row with location, units, and status.
- Conflicts and gaps are open questions, not silently chosen values.

## Where it fits

`ref-intake` is an on-ramp before [engineering-sheet](./engineering-sheet.md). [model-intake](./model-intake.md) handles existing geometry; `ref-intake` handles the external evidence. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
