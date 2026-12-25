# Engineering Sheet Format

Use this structure. Keep every table row concrete: a check the verifier can run or an observation the reviewer can see.

```markdown
# Engineering Sheet: <feature or part name>

Status: draft
Sign-off: <name>, <YYYY-MM-DD> | pending human confirmation (<trial authorization>)
Sheet revision: 1

## Problem and Requirements

<What problem is solved, boundary conditions, requirements. Cite the user decisions.>

## Truth Artifact and Deliverable

- Truth artifact(s): <STEP / STL / 3MF / .blend / GLB / drawing / renders>
- Modeling source: <canonical source name>
- Consumer: <who uses the artifact and in which format>
- Rebuild command: <command reproducing the artifact>
- Deliverable contract: <drawing / BOM / annotations / export settings / units-frame-naming; read-back requirement>

## References

| Ref | Source | Version / Date | Authority | Constrains |
| --- | --- | --- | --- | --- |
| `ref/specs/...` | <origin> | <date> | <authority order> | <what it fixes> |
| `ref/datasheets/...` | <manufacturer / standard> | <date> | <authority order> | <interface dimensions> |

The example rows use the default `ref/` layout; cite whatever indexed path the repo uses. Reference values cite their extraction record/location; when references conflict, cite the authority ordering from the reference index and list unresolved conflicts as open questions.

## Dimensions

| ID | Dimension | Nominal | Unit | Tolerance | Provenance | Source |
| --- | --- | --- | --- | --- | --- | --- |
| D-01 | <e.g. module m> | 1.5 | mm | ±0.01 | standard | `ref/standards/gear-geometry.md`; ISO 53 |
| D-02 | <e.g. center distance a> | 45 | mm | ±0.05 | derived | a = m(z1+z2)/2 from D-01, D-03, D-04 |
| D-03 | <e.g. housing wall> | 4 | mm | ±0.05 | measured | `ref/measurements/...` |
| D-04 | <e.g. output gear envelope> | 63 | mm | ±0.2 | measured | `ref/measurements/...`; faceted read-back allowance |

Provenance values:

- `measured`: taken from physical reality or a measured baseline; cite the measurement file and method.
- `user`: stated or chosen by the user; cite the requirement or decision.
- `standard`: taken from a standard, datasheet, or supplier drawing; cite the indexed reference path.
- `derived`: computed from other dimensions; give the formula and the input dimension ids (which keep their own provenance).
- `assumed`: not traceable yet; create an open question and resolve it before sign-off.

Values that are not required to a tolerance say `reference` in the Tolerance column.

## Tolerances and Fits

| Pair | Fit / clearance | Value | Basis |
| --- | --- | --- | --- |
| <part A ↔ part B> | <fit / safety gap / functional gap> | <value + unit> | <`ref/...` or requirement> |

When a reference records a measured baseline but no minimum, state the rule (for example `min = baseline` or `> 0 for non-interference`), its justification, and its source; record it as an open question if no defensible rule exists.

## Critical Characteristics and Tolerance Stack

(Omit when the profile and requirements have no toleranced critical characteristic.)

| CC id | Characteristic | Dimension(s) | Requirement | Method | Stack result | Margin | Inspection / check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CC-01 | <fit / clearance / position> | D-0x, D-0y | <allowed range> | worst-case / RSS / Monte Carlo | <result + uncertainty> | <margin> | <V-id and measuring method> |

Methods, contributors, and inspection plans follow `tolerance-stack`; every CTQ names its contributors, sources, exclusions, and measuring uncertainty.

## Interfaces and Mates

| Interface | Parts | Type | Requirement |
| --- | --- | --- | --- |
| <name> | <A ↔ B> | <fit / flush contact / fastener / clearance> | <what must hold> |

## Manufacturing Constraints

- Process and material: <...>
- Build envelope: <...>
- Checks: <wall thickness, overhang, tool access, draft, tolerance stack, ...>
- Known simplifications: <what is simplified on purpose and why it is acceptable>

## Verification Plan

| Check id | Kind | Method | Threshold | Threshold source | Evidence |
| --- | --- | --- | --- | --- | --- |
| V-01 | geometry.validity | kernel check | all parts watertight, 0 non-manifold edges | this sheet | report.json |
| V-02 | assembly.contact | kernel contact graph | required mates present | sheet Interfaces and Mates | report.json |
| V-03 | fit.clearance | kernel distance query | >= <value> | `ref/specs/clearance-budget.md` | report.json + render |
| V-04 | geometry.dimension | kernel bbox / size | <value ± tolerance> | D-0x | report.json |
| V-05 | <e.g. physics / DFM> | <analytic / simulation / prototype / manual> | <threshold + source> | <sheet / ref / standard> | <report + evidence path> |

Check kinds follow `model-verification/CHECKS.md`; the `Method` column uses the method classes owned by `model-verification/REPORT-FORMAT.md`. A check the kernel cannot measure is recorded as `manual` (or another non-kernel method) with its basis, or as an open question; never as a kernel pass. Mandatory checks come from the artifact profile and process profile (`PROFILES.md`, `manufacturing-checks`). The plan is fixed before build; changing a threshold or check is a revision.

## Staged Verification

| Check id | What is deferred | Reason | Next stage / trigger | Owner |
| --- | --- | --- | --- | --- |
| <V-xx> | <check or physical validation not runnable now> | <no hardware / later phase / pending capability> | <production release / prototype round / next stage> | <owner> |

(Omit this section when every verification row is runnable at the current stage.)

## Out of Scope

<What this build does not cover.>

## Open Questions

| Q id | Question | Owner | Blocks |
| --- | --- | --- | --- |
| Q-01 | <question raised by an assumed value or missing reference> | user | D-03 |

## Risk and Assumptions

| R id | Assumption / risk | Impact if wrong | Validation / evidence | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| R-01 | <missing load, material data, environment assumption, one-way-door risk> | <what breaks / cost> | <analytic / simulation / prototype / inspection plan> | user | open |

## Revisions

| Rev | Date | Change | Reason | Approved by |
| --- | --- | --- | --- | --- |
| 1 | <date> | Initial signed sheet | <...> | <name> |
```

`Status` is `draft` while unsigned (build blocked), and `ready-for-agent` once signed or explicitly authorized for a recorded trial; see Rules.

## Rules

- Sign-off is human: record the name and date, never fill it for the user. Without a human available, record `pending human confirmation` with the explicit trial authorization and use `Status: ready-for-agent` for the authorized trial scope only; with no sign-off and no trial authorization the sheet stays `draft` and blocks build.
- Every dimension row has a provenance value and a source; `derived` names its formula and inputs; `assumed` always links an open question. A value whose only source is the current model source or source comments is a measured baseline/regression value (provenance `measured`), not a design derivation; say so in Source.
- Conflicting references (arithmetic mismatch, document vs model contradiction, stale revision) become an open question listing both values and their sources; do not pick one silently.
- Coverage: every mating, moving, or nearby critical pair either has a fit/clearance row plus a verification check, or an explicit exclusion/open question.
- Every verification-plan row has a threshold source that resolves to a sheet section or indexed reference path; a threshold derived from a reference baseline names its rule; the `Method` column uses the report method values and non-kernel methods state their basis.
- Mandatory profile/process checks and the deliverable contract from `docs/agents/modeling.md` and `PROFILES.md` appear in the plan or are explicitly excluded with an open question. When a discipline does not apply (tolerance stack, process checks, physical claims, prototype validation), omit its section or write `N/A — <reason>`; absence is not a finding.
- Every physical claim (strength, stiffness, thermal, flow, life, motion) and every critical characteristic has a method, assumptions, margin, and evidence path; unresolved assumptions live in Risk and Assumptions.
- One-way doors (tooling, purchase, production release) and safety/regulatory releases require explicit named human approval recorded in the sheet or delivery record; the agent never signs.
- After sign-off, edit by appending to Revisions; do not rewrite signed rows or delete failed checks. Implementation-only changes that preserve governed dimensions, tolerances, interfaces, process constraints, references, and verification thresholds need no revision: rerun the affected checks and regression and record the evidence.
- Keep the sheet short enough to read: table rows over prose paragraphs, one row per decision.
- Coverage: every dimension/requirement has a verification-plan row, or is explicitly marked informational/unverified in the sheet. A threshold asserts every numeric clause in its row; if a check cannot measure one, split the check or raise an open question.
- Method truthfulness: the verification-plan Method column uses the method classes owned by `model-verification/REPORT-FORMAT.md` and matches how the actual value was obtained. Source-text parsing is `derived`; recorded human observation is `manual`.
- Revision freshness: `Sheet revision` in the header is the value reported in `report.json` `sheet.revision`; `sheet.sha256` hashes the sheet file. After any sheet revision, update the verifier's check table/constants, rerun verification, and confirm the report's revision/hash match the current sheet before delivery. Unresolved open questions that block production/manufacturing must be named as blocking; trial-only assumptions and their authorization are labelled.
- Staged vs out-of-scope vs failed: a check that is runnable but fails is a report `pass: false`. A check that cannot run at this stage belongs in `Staged Verification` and is carried into report `limitations` (`kind: staged`, affected check ids), not into passing checks. A requirement deliberately excluded for all stages belongs in Out of Scope. A check whose threshold, capability, or required human observation is still open is not a pass: mark it `pass: false` or stage it.
- Manual observation vs desk review: `manual` evidence names the observer and method; human confirmation pending keeps the check non-passing or staged. An agent desk review is not human observation.
- Accepted `threshold_source` forms: `sheet: <row id>` (for example `sheet: V-07` or `sheet: D-05`), an indexed reference path `<path>` (optional `#section/page`; for example `knowledge/specs/...`, `ref/...`, or a URL), or `provisional: setup` for pre-sheet setup trials only. Final checks cite the sheet or an indexed reference path.
