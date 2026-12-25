---
name: ref-intake
description: "Collect, extract, and reconcile modeling references into the workspace evidence register."
disable-model-invocation: true
---

# Reference Intake

References arrive as PDFs, drawings, datasheets, standards, CSV measurements, scans, and images, often conflicting or stale. This skill turns them into the workspace **evidence register**: every file indexed with source, version, authority, and constraints; every used value traceable to a location; every conflict or gap raised as a question.

## Preconditions

- Modeling config and `ref/` exist; if not, tell the user to run `/setup-modeling-skills`.
- Issue tracker config in `docs/agents/issue-tracker.md`; if missing, use local markdown under `.scratch/<feature-slug>/`.

## Process

1. **Collect without altering originals.** Explore `ref/`, paths the user names, and the source workspace. Copy needed references into the mapped `ref/` subdirectories and index columns configured in `docs/agents/modeling.md` (defaults in its Reference inputs section); record the original path in Source. Never modify or delete the originals. Record each file's hash when the format is binary and versioning matters. If only derivative digests/notes exist (Markdown summaries of drawings or datasheets) and the primary PDFs/files are absent, index the digest as `derivative`, mark the authority lower with a caveat, and list the missing primary source as a gap.
2. **Index every entry** in `ref/README.md` using the configured columns. Set **Authority** by the project's intent (for example customer drawing vs supplier datasheet vs standard vs measured as-built, with as-designed vs as-built explicitly stated). Propose the ordering and have the user confirm it; record the ordering rule in `ref/README.md` and never pick silently.
3. **Extract every used value.** For each dimension, tolerance, load, interface, material property, or threshold the model will depend on, create a row in the feature's extraction record (local tracker: `.scratch/<feature-slug>/ref-intake.md`):
   - value, unit, and conversion if the source uses another unit;
   - exact location: file, page/figure/table/row/view;
   - interpretation and any assumptions;
   - coordinate frame, scale, projection convention, and datum references where visible;
   - linked dimension/check id when already known;
   - status (`confirmed` / `conflicting` / `missing`).
4. **Reconcile conflicts and gaps.** Arithmetic mismatches, drawing-vs-datasheet contradictions, stale revisions, unit/frame mismatches, and doc-vs-model contradictions go into a conflict table listing both values and sources. Each becomes an open question (`Q-xx`) handed to the engineering sheet. Missing values and unreadable/incomplete drawings go into a gap list. Do not choose a value silently.
5. **Hand off.** Summarize the evidence register, extraction record, conflicts/open questions, and any missing references the user must supply. The engineering sheet cites extraction rows and `ref/` paths.

## Done when

- Every reference is copied/indexed with source, version/date, authority, and constraints; originals are untouched.
- Every value the build depends on has an extraction row with file/location, units, and status.
- Units, scale, coordinate frame, and projection conventions are recorded.
- Conflicts and gaps are listed as open questions with both sides and their sources.
- The authority ordering is recorded; when no live user is available (automation/trial), mark it `pending user confirmation` in the extraction record and hand it to the sheet as an open question.

## Reference

- [engineering-sheet](../engineering-sheet/SKILL.md) and its [format](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md) consume the extraction record and open questions.
