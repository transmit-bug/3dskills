---
name: prototype-validation
description: "Plan and record physical validation of a model when kernel or simulation cannot settle a physical question: sample build, measurements, correlation, and revision triggers."
disable-model-invocation: true
---

# Prototype Validation

Kernel checks prove geometry; simulation proves behavior under assumptions. Physical validation produces **inspection/prototype evidence** when a physical question remains. This skill plans it, keeps the evidence traceable, and feeds the result back into the brief, sheet, model, and verifier.

## Applies when

Use when a physical question cannot be settled by kernel or simulation and a sample or test adds evidence (fit, function, durability, printability, assembly, ergonomics). When no such question exists, record `N/A — no physical validation needed`; no sample or test is required. In formal work, thresholds come from the signed or trial-authorized engineering sheet; in informal work, plan against the design brief or task acceptance and label results as exploratory evidence, not formal release proof.

## Preconditions

- No setup is required. Read modeling config and reference locations when present; the kernel skill or tool is available for inspect/measure/read-back when needed.
- Formal work: an engineering sheet with verification-plan rows to validate exists; if not, tell the user to run `/engineering-sheet`.
- Informal work: the design brief or task acceptance is enough.
- Kernel or simulation evidence already exists where applicable; validate what is still physically open instead of re-testing what the kernel proves.

## Process

1. **Define the physical questions.** List the verification rows/CTQs or brief acceptance criteria that need physical evidence (fit/interface, function/motion, durability/strength, printability/manufacturability, assembly/ergonomics) and link each to its acceptance threshold. State what is already proven by kernel or simulation. In formal work, if a threshold has no source, record an open question (`Q-xx`) in the validation record, tell the user to run `/engineering-sheet` for a revision, and mark that test row **BLOCKED — NO THRESHOLD** until resolved; if the sheet has no `prototype`/`inspection` rows, propose them in the validation plan and request a sheet revision rather than rewriting the signed sheet silently. In informal work, use the brief or task acceptance; if it is missing, record the question and agree the criterion with the user.
2. **Write the validation plan** in the feature directory (`prototype-validation.md` for local markdown; resolve the feature directory from `docs/agents/issue-tracker.md`, defaulting to `.scratch/<feature-slug>/` matching the sheet):
   - sample identity: quantity, process/material, build orientation/settings, lot/traceability, who builds it;
   - test setup, load/conditions, fixtures, environment, stop/safety criteria;
   - measurements: which CTQ, instrument/method, uncertainty, datum/reference frame, sampling plan;
   - acceptance criteria: values/thresholds from the engineering sheet, or from the design brief/task in informal work, plus the pass/fail rule and treatment of inconclusive results;
   - model predictions to compare against (from the sheet/report);
   - cost/time and one-way-door approvals (purchased tooling/production parts need named human approval).
   Present the plan to the user before building or measuring; a plan can be reviewed asynchronously. If no live user is available, record the plan as pending review/approval in the validation record and continue only with steps explicitly authorized (plan-only status); do not fabricate execution.
3. **Build and document the sample.** Record what was actually made (process deviations, material batch, photos, serial/ID). Keep the sample traceable; store raw data under the feature directory or a linked evidence path; never overwrite reference inputs.
4. **Measure and compare.** Execute the measurements with the planned instruments and uncertainty; record actual values, units, datum, and raw data. Compare against the sheet thresholds and the model prediction: deviation, direction, magnitude. Classify each row **PASS**, **FAIL**, **INCONCLUSIVE**, **PLANNED**, or **BLOCKED — <reason>**; an inconclusive result names the cause and next action instead of being rounded to pass. In plan-only or blocked-physical runs, rows stay `PLANNED` or `BLOCKED — <reason>`; never fabricate measurements or PASS results.
5. **Correlate and revise.**
   - **PASS**: mark the sheet rows satisfied with `prototype`/`inspection` evidence (cite evidence path) and note conditions/sample-size limitations; carry into delivery.
   - **FAIL or model mismatch**: call `diagnosing-model` ([diagnosing-model/SKILL.md](../diagnosing-model/SKILL.md)) for the root cause. Fix only in a copy/new sample; if a dimension, tolerance, process limit, or verification threshold must change in a signed sheet, follow the revision rule in [ENGINEERING-SHEET-FORMAT.md](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md) with user approval; in informal work, record the changed decision in the brief or task note. If the model predicted wrong, update the model or simulation assumptions, not just the product.
   - Add or update a verification check/fixture when the failure mode can be regression-tested; otherwise record it as a manual/inspection check with the evidence pointer.
6. **Record and hand off.** Update the validation record with plan vs actual, measurements, pass/fail/inconclusive classification, deviations, sheet rows affected, required revisions, and retained sample/raw-data paths. Delivery must cite this record and any limitations.

## Done when

- When no physical question exists, `N/A — no physical validation needed` is recorded and no plan is invented.
- Every physical question has a plan, acceptance criteria from the sheet or brief/task, and measured evidence with uncertainty, or an explicit reason it could not be executed (`PLANNED`, `BLOCKED — <reason>`). A plan-only run is complete when the plan exists, pending review/approvals are recorded, and no results are fabricated.
- Each executed row is classified PASS/FAIL/INCONCLUSIVE; inconclusive and blocked items have a next action. Plan-only rows are PLANNED or BLOCKED with reasons.
- Model/sheet/verifier are updated through proper revisions for any mismatch; no thresholds were lowered silently; missing thresholds are recorded as `Q-xx` and block the affected test row.
- Deviations, sample conditions/limitations, and retained evidence paths are recorded in the validation record and referenced by delivery.

## Reference

- [physics-verification](../physics-verification/SKILL.md): evidence classes, assumptions, correlation, and margins.
- [engineering-sheet](../engineering-sheet/SKILL.md): thresholds and revision rules.
- [deliver-model](../deliver-model/SKILL.md): delivery evidence package.
- [diagnosing-model](../diagnosing-model/SKILL.md): root-cause loop for FAIL or model-mismatch results.
- [model-verification/REPORT-FORMAT.md](../model-verification/REPORT-FORMAT.md): `prototype`/`inspection` method classes and `evidence` pointers for validation rows.
