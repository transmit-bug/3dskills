---
name: ref-intake
description: "Index and reconcile modeling references into the workspace evidence register: sources, authority, extracted values, conflicts, and gaps."
disable-model-invocation: true
---

# Reference Intake

References arrive as PDFs, drawings, datasheets, standards, CSV measurements, scans, and images, often conflicting or stale. This skill turns them into the workspace **evidence register**: every source indexed with location, version, authority, and constraints; every load-bearing value traceable to a location; every conflict or gap raised as a question.

## Preconditions

- No setup is required. Look for existing reference homes: `knowledge/`, `docs/`, `ref/`, a README, or URLs the user names.
- Read `docs/agents/modeling.md` and the tracker config in `docs/agents/issue-tracker.md` when they exist; otherwise use local markdown under `.scratch/<feature-slug>/` when a file is needed.
- References are optional. If the work has none (concept stage, teaching example, pure geometry), record `References: none (<reason>)` and continue the work without reference intake.

## Process

1. **Locate without altering originals.** Survey the repo and paths the user names. Index sources in place by default: record path/URL, source, version/date, authority, what it constrains, and a hash when versioning matters. Copy a source only when it is volatile, lives outside the repo, or the user asks; copy it into the configured reference directory or the repo's reference home and record the original path. Never modify or delete originals. If only derivative digests/notes exist and primary files are absent, index the digest as `derivative`, mark its authority lower with a caveat, and list the missing primary as a gap.
2. **Index the entries.** Use the repo's existing index and columns; when creating a fresh reference home, use the columns configured in `docs/agents/modeling.md` (the seed owns the default columns). Set **Authority** by the project's intent (for example customer drawing vs supplier datasheet vs standard vs measured as-built, with as-designed vs as-built explicit). Propose the ordering and have the user confirm it; record the ordering rule and never pick silently.
3. **Extract load-bearing values only.** For each dimension, tolerance, load, interface, material property, or threshold the model depends on, add a row to the extraction record (resolve its path from the tracker/repo; local fallback `.scratch/<feature-slug>/ref-intake.md`):
   - value, unit, and conversion if needed;
   - exact location: file/URL, page/figure/table/row/view;
   - interpretation and assumptions;
   - coordinate frame, scale, projection convention, and datum references where visible;
   - linked dimension/check id when known;
   - status (`confirmed` / `conflicting` / `missing`).
   Do not transcribe values the work does not use.
4. **Reconcile conflicts and gaps.** Arithmetic mismatches, drawing-vs-datasheet contradictions, stale revisions, unit/frame mismatches, and doc-vs-model contradictions go into a conflict table listing both values and sources. Each becomes an open question (`Q-xx`) for the brief or sheet. Missing or unreadable values go into a gap list. Do not choose a value silently.
5. **Hand off.** Summarize the evidence register, extraction record, conflicts/open questions, and any missing sources the user must supply. The brief or sheet cites extraction rows and reference paths.

## Done when

- Every reference actually used is indexed in place (or copied when needed) with source, version/date, authority, and constraints; originals are untouched. If there are no references, the record says `References: none (<reason>)` and the work continues.
- Every load-bearing value the build depends on has an extraction row with location, units, and status.
- Units, scale, coordinate frame, and projection conventions are recorded where relevant.
- Conflicts and gaps are listed as open questions with both sides and their sources.
- The authority ordering is recorded; when no live user is available, mark it `pending user confirmation` and hand it to the brief or sheet as an open question.

## Reference

- [engineering-sheet](../engineering-sheet/SKILL.md) and its formats consume the extraction record and open questions.
