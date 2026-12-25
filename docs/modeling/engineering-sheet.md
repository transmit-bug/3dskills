## What it does

`engineering-sheet` turns grilling, research, and prototype findings into the **engineering sheet**: one signed document fixing the truth artifact, cited references, dimensions with provenance, tolerances and fits, interfaces, manufacturing constraints, and the verification plan. It is the modeling commitment point; a human signs it, and the agent drafts and challenges the numbers.

## When to reach for it

You invoke this by typing `/engineering-sheet`, and the agent won't reach for it on its own. Reach for it before any geometry build or verification, after requirements and references have been gathered. For gathering the requirements in the first place, use [grill-with-docs](../../skills/productivity/grill-with-docs/SKILL.md); for slicing the result, use [to-tickets](../../skills/productivity/to-tickets/SKILL.md).

## Prerequisites

[setup-modeling-skills](./setup-modeling-skills.md) has configured the modeling repo and `ref/` holds the reference inputs. Missing glossary, ADR, or issue-tracker files are not blockers: proceed with the project's vocabulary and the local markdown feature directory.

## Dimension provenance

Every dimension carries one of five provenance values: `measured` (cite the measurement file), `user` (cite the requirement or decision), `standard` (cite the standard or datasheet), `derived` (formula and input dimension ids), or `assumed` (must link an open question). The sheet cannot be signed while an assumption lacks its question. A threshold derived from a reference baseline names its rule; conflicting references become open questions listing both values; the verification plan is written before the build and changing a threshold is a sheet revision, not a build tweak. Trial runs without a human sign-off record `pending human confirmation` with the explicit authorization.

## It's working if

- Every dimension row has a unit, tolerance, provenance, and resolving source.
- Every verification-plan row has a check id, threshold, and threshold source.
- The user's name and date appear in sign-off (or a trial authorization is recorded with pending sign-off); post-sign-off changes appear in the revisions table.
- The build reads the sheet instead of the chat history.

## Where it fits

`engineering-sheet` is a chain step between requirements and build: [grill-with-docs](../../skills/productivity/grill-with-docs/SKILL.md) -> `engineering-sheet` -> build slices (optional `/to-tickets` tickets) -> [build-verify](./build-verify.md). Its verification plan follows [model-verification](./model-verification.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
