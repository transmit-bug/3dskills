---
name: engineering-sheet
description: "Turn inputs into the modeling commitment point: a short design brief, or a signed engineering sheet when formal acceptance is needed."
disable-model-invocation: true
---

# Engineering Sheet

The **commitment point** fixes what will be built, against which references, to which dimensions and tolerances, and how acceptance will be judged. Its depth follows the work:

- **Design brief** (default): a short, non-blocking record of intent, sources, key parameters, open questions, and declared acceptance. It is not signed and never blocks a build.
- **Engineering sheet** (formal acceptance): the full signed or trial-authorized document with provenance, tolerances, verification plan, risks, and revision history. It is the source of truth for build and review when the work needs formal acceptance.

Signing a formal sheet is a human act. The agent drafts and challenges, the human confirms; after sign-off, governed changes append a revision rather than silently rewriting the sheet.

## Preconditions

- No setup is required. Read `docs/agents/modeling.md`, the configured reference locations, `GLOSSARY.md`, ADRs, and `docs/agents/domain.md` when they exist; when they are missing, proceed silently using the project's existing vocabulary and do not block.
- When references are messy or conflicting, tell the user to run `/ref-intake`; when geometry already exists, tell them to run `/model-intake`. Consume their records and baseline values when present.
- Read the issue tracker config in `docs/agents/issue-tracker.md`. If it is missing, use the local markdown convention `.scratch/<feature-slug>/` when a file is needed; a brief may also stay in the conversation.

## Process

1. **Collect the inputs.** Gather decisions from the conversation or grilling session, primary-source values from references (extraction records when present, citing file/location), and conclusions from prototypes or research. Separate **measured truth** from **user intent**.
2. **Choose the commitment depth.** Use a **design brief** unless the work needs formal acceptance — manufacturing or production delivery, safety or regulatory approval, signed handoff, a one-way door, or a deterministic PASS claim. When formal acceptance is needed, use the full engineering sheet. Ask the user only when the work's claim is unclear; do not infer formal depth from the presence of CAD files.
   - **Brief:** use [DESIGN-BRIEF-FORMAT.md](./DESIGN-BRIEF-FORMAT.md). Record intent, consumer, declared acceptance (script pass / visual review / human accepted / explanation check), sources, key parameters, open questions, and simplifications. Missing sources stay open questions, not blockers.
   - **Engineering sheet:** use [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md). Every dimension row carries a unit, tolerance (or `reference`), provenance, and source; every verification-plan row names a check id, method, threshold, threshold source, and required evidence.
3. **Bring in the right vocabulary only when its condition holds.** Use `tolerance-stack` when there are toleranced critical characteristics, fits, or stack-ups; `manufacturing-checks` when a process/material is chosen or production deliverables are needed; `physics-verification` when a physical claim goes beyond geometry; `model-design` when governing parameters, datums, interfaces, or configurations matter. Mandatory artifact-profile/process checks belong in a formal sheet's verification plan; when a discipline does not apply, omit it or record `N/A — <reason>` instead of inventing checks.
4. **Challenge every number** against its source using the provenance, derived-formula, conflict, baseline, and threshold rules owned by [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md). In a formal sheet, a blocking threshold with no resolving sheet or reference source is a finding, not a number. In a brief, an unsourced value is an open question.
5. **Confirm with the user.** For a formal sheet, present the draft, open questions, risk/assumption register, and deviations; resolve or explicitly accept assumptions, and ask the user to confirm before recording sign-off. Never sign on the user's behalf. One-way doors (tooling, purchase, production release) and safety/regulatory releases need explicit named human approval. If no human is available (automation or explicit trial authorization), record `Sign-off: pending human confirmation`, cite the authorization, and mark the sheet ready for the trial scope only; never write a human name. A design brief needs no sign-off.
6. **Publish.** Resolve the location from the tracker config or the repo's convention; with the local tracker use `.scratch/<feature-slug>/`. A brief may stay in the conversation or in design notes when persistence is not needed. Write a formal sheet as `engineering-sheet.md`; once signed and ready for build, set `Status: ready-for-agent` at the top. To split it into vertical slices, point the user to `/to-tickets` when available; otherwise the sheet's verification plan groups are the slices.
7. **Keep revisions honest.** For a signed formal sheet, follow the revision rule in [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md): changes to governed dimensions, tolerances, interfaces, process constraints, references, or verification thresholds append a revision naming what changed, why, and who approved. Implementation-only changes that preserve those values need no revision: rerun the affected checks and regression and record the evidence. Never silently weaken the verification plan to make a build pass. For a brief, update it and note the date of a changed decision.

## Done when

- **Brief:** the record names intent, acceptance, key parameters with sources, open questions, and simplifications; it is not signed and no formal PASS is claimed.
- **Formal sheet:** the sheet exists at the resolved location and follows the format; every dimension has provenance and a resolving source; `derived` values name formula and inputs; `assumed` values link an open question; every dimension/requirement is covered by a verification-plan row or marked informational/unverified; every row has a check id, threshold, threshold source that asserts every numeric clause, and a `method` matching how the value was obtained; applicable profile/process checks and the deliverable contract are present or explicitly recorded `N/A — <reason>` / excluded with an open question; critical characteristics and physical claims have the evidence their conditions require; one-way-door and safety/regulatory approvals are named humans or explicitly pending; the user confirmed and signed, or a trial authorization is recorded with pending sign-off; the sheet is not left in draft for a formal build to start against.

## Reference

- [DESIGN-BRIEF-FORMAT.md](./DESIGN-BRIEF-FORMAT.md): default design brief template.
- [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md): formal sheet sections, tables, provenance rules, sign-off, and revision history.
