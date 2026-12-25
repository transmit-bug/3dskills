---
name: engineering-sheet
description: "Turn grilling, research, and prototype findings into a signed engineering sheet: the modeling commitment point."
disable-model-invocation: true
---

# Engineering Sheet

The **engineering sheet** is the modeling commitment point: one document that fixes what will be built, against which references, to which dimensions and tolerances, and how PASS will be judged; build and review read it as the source of truth.

Signing it is a human act. The agent drafts and challenges, the human confirms; after sign-off, changes append a revision rather than silently rewriting the sheet.

## Preconditions

- Modeling config and reference directory exist. If not, tell the user to run `/setup-modeling-skills`.
- When references are messy or conflicting, tell the user to run `/ref-intake`; when geometry already exists, tell them to run `/model-intake`. Consume their extraction records and baseline values.
- Read `docs/agents/modeling.md`, `ref/`, and `GLOSSARY.md`, ADRs, `docs/agents/domain.md` when they exist. When glossary, ADR, or domain-doc files are missing, proceed silently using the project's existing vocabulary; do not block or invent them.
- Read the issue tracker config in `docs/agents/issue-tracker.md`. If it is missing, use the local markdown convention: write the sheet to `.scratch/<feature-slug>/engineering-sheet.md`.

## Process

1. **Collect the inputs.** Gather decisions from the conversation or grilling session, primary-source values from `ref/` (extraction record from ref-intake when present, citing file/location), and conclusions from prototypes or research. Separate **measured truth** (from `ref/measurements`) from **user intent** (requirements and chosen values).
2. **Draft the sheet** using [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md). Every dimension row carries a unit, tolerance, provenance, and source. Every verification-plan row names a check id, method, threshold, threshold source, and required evidence.
3. **Bring in the right vocabulary.** Use `tolerance-stack` for critical characteristics, stack-ups, fits, thermal/measurement uncertainty, and inspectability; `manufacturing-checks` for process-profile DFM/DFA checks and the deliverable contract; `physics-verification` for physical claims (analytic/simulation/prototype/inspection); `model-design` for governing parameters, datums, interfaces, and configurations. Mandatory checks from the artifact profile (`model-verification/PROFILES.md`) and process belong in the verification plan.
4. **Challenge every number** against its source using the provenance, derived-formula, conflict, baseline, and threshold rules owned by [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md). A threshold with no sheet or reference source is a finding, not a number.
5. **Confirm with the user.** Present the draft, the open questions, the risk/assumption register, and any deviations from earlier decisions. Resolve or explicitly accept assumptions. Ask the user to confirm before recording sign-off; never sign on the user's behalf. One-way doors (tooling, purchase, production release) and safety/regulatory releases need explicit named human approval. If no human is available (automation or explicit trial authorization), record `Sign-off: pending human confirmation`, cite the authorization, and mark the sheet ready for the trial scope only; never write a human name.
6. **Publish.** Write the sheet to the configured issue tracker feature directory as `engineering-sheet.md` (local markdown: `.scratch/<feature-slug>/engineering-sheet.md`). Once signed and ready for build, set `Status: ready-for-agent` at the top. To split it into vertical build slices, point the user to `/to-tickets` when the engineering skills are installed (user-invoked, so the human runs it); otherwise the sheet's verification plan groups are the slices.
7. **Keep revisions honest.** After sign-off, append a revision row for any change to dimensions, tolerances, references, or verification thresholds, naming what changed, why, and who approved. Never silently weaken the verification plan to make a build pass.

## Done when

- The sheet exists at the configured tracker location and follows the format.
- Every dimension has provenance and a resolving source; every `derived` value names its formula and inputs; every `assumed` value links an open question.
- Every dimension/requirement is covered by a verification-plan row or explicitly marked informational/unverified; every row has a check id, threshold, threshold source that asserts every numeric clause, and a `method` matching how the value was obtained; mandatory artifact-profile/process checks and the deliverable contract are present or explicitly excluded.
- Critical characteristics have a tolerance stack method/result/margin/inspection plan; physical claims have a method, assumptions, margin, and evidence; unresolved assumptions are in the Risk and Assumptions register.
- One-way-door and safety/regulatory approvals are named humans or explicitly marked pending.
- The user has confirmed and signed (or a trial authorization is explicitly recorded with pending sign-off); open questions are resolved or explicitly accepted.
- The sheet is not left in draft for a build to start against.

## Reference

- [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md): sections, tables, provenance rules, sign-off and revision history.
