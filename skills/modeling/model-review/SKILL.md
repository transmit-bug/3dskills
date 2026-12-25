---
name: model-review
description: "Two-axis review of a modeling build against Standards (this repo's modeling conventions and untraceable-risk smells) and the Sheet (the signed or trial-authorized engineering sheet). Use when asked to review a model, build, slice, or delivery package."
---

Two-axis review of a modeling build:

- **Standards**: does the build follow this repo's documented modeling conventions and avoid untraceable-risk smells?
- **Sheet**: does the build faithfully satisfy the signed or trial-authorized engineering sheet?

For a build with a signed or trial-authorized engineering sheet and modeling config, both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

For a build with no engineering sheet or no modeling config (concept, teaching, or informal work), run a **lightweight read-only review** instead: concrete observations and suggestions from the files that exist, the Sheet axis skipped and noted, and missing config, profile, or sheet never reported as a finding.

## Process

### 1. Pin the review scope

Whatever the user names is the scope: a slice, a delivery package, a build directory, an artifact plus `report.json`, or the current model source. Record the exact files:

- Modeling config (`docs/agents/modeling.md`), engineering sheet, report (`output/report.json`), renders, truth artifacts, model source, the reference index, and any delivery record.
- For a legacy workspace, note the baseline from model intake instead of a diff.

If the scope is unclear, ask; if the user is away, review the latest PASS report and its sheet revision when they exist, otherwise review the current files.

### 2. Identify the sheet and standards sources

**Sheet**: the signed or trial-authorized engineering sheet (local tracker: `.scratch/<feature-slug>/engineering-sheet.md`) referenced by the build or report. If none exists, the Sheet axis is skipped and reported as "no sheet available".

**Standards**: every repo/project file that documents modeling conventions, from two places: the target workspace's own documents and the modeling-suite contract docs referenced by the skills. Collect what exists, in this order:

1. `docs/agents/modeling.md`, artifact profile (`model-verification/PROFILES.md`), kernel adapter notes.
2. Workspace `AGENTS.md`, `CONTRIBUTING.md`, `GLOSSARY.md`, ADRs in `docs/adr/`.
3. Reference sources and extraction notes from the configured reference locations (for example `knowledge/`, `docs/`, `ref/`).

Read both locations when present; do not invent workspace conventions that do not exist. In a formal review with a modeling config present, if the config omits the artifact profile, record that as a **Standards finding**; inferring a candidate profile only orients the review, and the inferred profile is never silently treated as declared. In a lightweight review, review against the repo documents that exist and note that the profile is not declared.

On top of repo documents, the Standards axis always carries this **modeling smell baseline**. Three rules bind it:

- **The repo overrides.** A documented repo standard always wins.
- **Documented breach vs smell.** Breaching a documented standard is a hard violation; each baseline smell is a labelled judgement call ("possible Silent simplification"), never a hard violation. Skip anything tooling enforces.
- **Bare constants can be legitimate.** A numeric literal is fine when it is a deliberate literal or matches a cited sheet row; flag it as a possible hardcoded dimension only when it duplicates a governing value or should derive from one.

Each smell reads what it is -> how to fix:

- **Hardcoded dimension**: a bare driving number in the model source that should derive from a governing parameter, datum, or sheet row. -> parameterize and cite the sheet/ref source.
- **Drifting parameter**: a requirement changed in one place while another part, check, or export still uses the old value. -> single source for the governing value; regenerate dependents.
- **Unnamed part or datum**: a part, coordinate frame, or datum is unnamed, mislabeled, or unresolvable in reports/exports. -> explicit names and datum convention in the model and config.
- **Duplicated feature**: the same feature is copy-pasted with drift risk. -> pattern, instance, or configuration table.
- **Fragile rebuild**: a feature relies on unconstrained sketches, unstable topology naming, or near-tangent booleans. -> anchor to datums/skeleton and simplify the construction.
- **Silent simplification**: threads, bearings, motors, fasteners, meshes, or internal detail reduced without recording the simplification and its impact. -> record it in the sheet/modeling config and mark affected checks manual/unsupported.
- **Stale artifact**: report, render, export, or comparison predates its source or does not match the declared rebuild/hash. -> rebuild from the documented command and read back.
- **Untraceable threshold**: a check threshold has no resolving sheet or reference source or derived rule. -> cite source or open question.
- **Orphan reference**: a cited reference path is missing, has no extraction record, or conflicts with the used value. -> fix the evidence register or raise the conflict.
- **Fake precision**: tolerance tighter than read-back/mesh/simulation resolution, or uncertainty omitted. -> record the allowance/uncertainty or loosen to capability.
- **Coverage gap**: a critical interface, motion, process, or physical check is missing without an explicit exclusion. -> add a check or an open question/exclusion in the sheet.
- **Deliverable gap**: truth artifact, drawing/BOM/export settings, read-back, or reproduce command missing for the declared deliverable. -> complete the deliverable contract.

### 3. Spawn both sub-agents in parallel

If this is a lightweight review (no modeling config or no signed or trial-authorized sheet, or the user asks for an informal review), skip the two-axis sub-agent fan-out: do one read-only pass over the files that exist, report concrete observations and suggestions, and note that Sheet was skipped. Do not report missing config, profile, or sheet as a finding.

For a full review, issue both sub-agent calls together, in the foreground, and aggregate the reports they return. If the host has no sub-agent tool, run the two axes as explicitly separated sequential passes (never blend their notes), state that sub-agents were unavailable, and keep the two reports unreconciled.

**Standards sub-agent prompt** includes:
- The scope files and standards-source files found in steps 1–2, plus the full smell baseline from step 2 (the sub-agent has no other access to it).
- The brief: "Report, with file/line or check-id where relevant, (a) every place the build violates a documented standard: cite the standard file and rule; and (b) any smell from the baseline you spot: name it and quote the evidence. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, smells are always judgement calls, and a documented repo standard overrides the baseline. Skip anything tooling enforces. Under 400 words."

**Sheet sub-agent prompt** includes:
- The engineering sheet contents, `report.json`, renders list, truth artifact metadata, modeling config, and any existing review/delivery record (omit when it does not exist yet).
- The brief: "Report, quoting the sheet line for each finding: (a) requirements, dimensions, tolerances, interfaces, process constraints, or verification rows missing or partial; (b) behaviour or deliverables in the build not asked for by the sheet (scope creep); (c) rows that look satisfied but are wrong or unverified (manual/unsupported methods, missing threshold sources, stale evidence, open questions not resolved, deviations not recorded). Flag unverified claims, one-way-door risks, and assumptions whose validation is missing. Under 400 words."

If the sheet is missing at prompt time after a full-review decision, fall back to the lightweight review and record the Sheet-skip note. If the review runs before delivery, the absence of a delivery note is expected, not a finding.

### 4. Aggregate

Present the two reports under `## Standards` and `## Sheet` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate.

End with a one-line summary: total findings per axis, and the worst issue within each axis (if any). Don't pick a single winner across axes.

Write the aggregated report to the tracker feature directory as `model-review.md` (local markdown: `.scratch/<feature-slug>/model-review.md`), or the user's requested path, and show it in the conversation.

## Done when

- For a full review, the two axis reports are written to `model-review.md` and shown in the conversation under `## Standards` and `## Sheet`, with a one-line counts-plus-worst-issue summary; sub-agents were used in parallel or the sequential fallback/disclosure is stated.
- For a lightweight review, concrete observations and suggestions are recorded from the existing files, with the Sheet-skip note and no missing-config/profile/sheet finding.
- Every finding cites a file/line, check id, or sheet line, and hard violations are labelled separately from judgement-call smells.

## Why two axes

A build can pass one axis and fail the other:

- Clean standards but wrong geometry or a missed sheet requirement -> **Standards pass, Sheet fail.**
- Matches the sheet nominally but hides a silent simplification, fake precision, or untraceable threshold -> **Sheet pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
