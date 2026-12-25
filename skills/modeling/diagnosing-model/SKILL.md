---
name: diagnosing-model
description: "Diagnosis loop for hard modeling failures: invalid or non-manifold solids, rebuild/boolean/constraint failures, interference, print failures, dimensional deviations, and export read-back failures. Use when a model fails to build, a check goes red, or a print/fit comes out wrong."
---

# Diagnosing Model

A discipline for hard modeling failures. It refuses to theorise until a **tight red-capable loop** exists. Skip phases only when explicitly justified.

When exploring the workspace, read `docs/agents/modeling.md`, `GLOSSARY.md`, the engineering sheet or design brief, and ADRs in the area when they exist. Missing config, sheet, or brief is not a blocker. Cite reference paths rather than pasting confidential customer data.

## Phase 1: Build a feedback loop

**This is the skill.** A tight pass/fail signal goes red on *this* symptom and green when it is fixed. Without one, no amount of staring at the model or the report will save you.

Spend disproportionate effort here. Ways to construct one, in roughly this order:

1. **Existing failing command or script**: run the project's own build, export, regenerate, or check command against the failing source.
2. **Render/visual diff**: render the failing case beside the target or last good render; the difference is the signal.
3. **Minimal slice/source**: a one-feature, one-part, or one-component copy that still fails the same way.
4. **Targeted kernel query or small script**: a single measurement, validity, contact, or clearance query added as a temporary check (keep it if it becomes the regression).
5. **Verifier fixture**: when a project verifier exists, run it with `--model`, `--out-dir`, `--report` overrides against a minimal seeded fixture or the failing source. If it has no overrides, run it on a copy so green evidence stays untouched.
6. **Differential loop**: old version vs new version, target vs as-built baseline, sheet value vs actual, or two parameter settings diffed on the same measurement.
7. **Read-back loop**: export the artifact and inspect it independently; a failure that disappears on export points at export/tessellation/units/frame.
8. **Cross-section / measurement probe**: cut, section, mass-property, or numeric probe at the reported location; use coordinates from the report when present.
9. **Physical/hardware loop**: print or measure a small coupon and feed the measured deviation back; keep printer/material/orientation fixed. For a human-measured step, use a scripted prompt so the result comes back parseable.
10. **Bisection harness**: if the failure appeared between two known-good revisions/parameters, automate "run at state X, check, repeat".

### Tighten the loop

- Faster: cache setup, narrow to the failing part/slice, skip whole-assembly renders during iteration.
- Sharper: assert the user's exact symptom (a specific failing check/measurement/feature), not "doesn't crash".
- More deterministic: pin kernel version/units/coordinate frame/seed/tessellation; isolate the file set; freeze environment differences.

### When you genuinely cannot build a loop

Stop and say so explicitly. List what you tried. Ask the user for access to the kernel/runtime, a captured report/model/artifact, or permission to add temporary instrumentation. Do **not** proceed to hypothesise without a loop.

### Completion criterion: a tight loop that goes red

Phase 1 is done when you can name **one command** you have **already run at least once** (show invocation and output), and it is:

- [ ] **Red-capable**: drives the actual failing path and asserts the user's exact symptom.
- [ ] **Deterministic**: same verdict every run.
- [ ] **Fast**: seconds, not minutes, where the kernel allows.
- [ ] **Agent-runnable**: unattended; a human only when a physical measurement is unavoidable.

If you catch yourself reading the model to build a theory before this command exists, **stop: that is the failure mode this skill prevents.** No red-capable command, no Phase 2.

## Phase 2: Reproduce + minimise

Run the loop and watch it go red. Confirm:

- [ ] The failure is the mode the **user** described, not a nearby different failure.
- [ ] It reproduces across runs (or at a high enough rate for flaky/physical failures).
- [ ] You captured the exact symptom (check id, measurement, error, image) for later verification.

### Minimise

Shrink the repro to the smallest scenario that still goes red: cut parts, features, parameters, references, and config **one at a time**, re-running after each cut and keeping only what is load-bearing. Done when removing any remaining element makes the loop green **for the specific symptom** — the whole suite may still have unrelated check failures; only the symptom check must stop failing.

Do not proceed until you have reproduced **and** minimised.

## Phase 3: Hypothesise

Generate **3–5 ranked hypotheses** before testing any one. Each must be falsifiable:

> Format: "If <X> is the cause, then <changing Y> will make the failure disappear / <changing Z> will make it worse."

Common modeling causes to consider: wrong parameter/dimension value, datum/frame/unit/scale error, reference conflict or stale revision, missing/wrong feature or boolean, unintended interference / clearance below budget, tolerance stack or measurement uncertainty, kernel limitation or faceting approximation, stale export or read-back mismatch, threshold source error.

**Show the ranked list to the user before testing.** Cheap checkpoint; proceed with your ranking if the user is AFK or unavailable (no live response). In an unattended trial, write the ranked hypotheses, their predictions, and the selected first probe into the diagnosis record before probing, so the ordering is auditable.

## Phase 4: Instrument

Each probe maps to a specific prediction from Phase 3. **Change one variable at a time.**

Preferred probes:

1. Kernel measurement at the reported location (coordinates, pair, feature id).
2. Isolate one part/feature or replace it with the simplest known-good primitive.
3. Audit units, coordinate frame, datum origin, and source-vs-export identity.
4. Compare against reference extraction values and the sheet's or brief's provenance.
5. Check kernel adapter capability/limitations before blaming the model (unsupported check, pair-only location, faceted rounding, nested-pair quirk).

Tag temporary debug evidence/artifacts with a unique prefix, e.g. `[DEBUG-a4f2]`, or isolate them in a dedicated diagnosis directory under the feature folder. Cleanup is then one grep or directory removal; a path prefix is sufficient, the bracket form is optional.

## Phase 5: Fix + regression check

If a correct verifier check or fixture seam exists:

1. Turn the minimised repro into a failing check or fixture at that seam and watch it fail for the right reason.
2. Apply the fix to the model source/parameters.
3. Watch the check pass; re-run the original (un-minimised) scenario.
4. Record the regression where it belongs: in a formal verification plan, add the check with its threshold source; otherwise keep a regression script, fixture, or task note recording the command and the observation that must fail. Do not invent a verifier or threshold.

If no correct seam exists, say so; record the gap as a finding. Restoring a value or feature that the engineering sheet already specifies needs no sheet revision; changing a dimension, tolerance, interface, or verification threshold in a signed sheet follows the revision rule in [ENGINEERING-SHEET-FORMAT.md](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md) with the user's approval. In informal work, record the changed decision in the brief or task note. If the root cause is a kernel limitation or reference contradiction, record it as a `limitation`/open question and fix it in the kernel skill or reference evidence—not by hacking the model.

## Phase 6: Cleanup

Required before declaring done:

- [ ] The failing source now passes the Phase 1 loop. Seeded-defect regression fixtures are intentional proof of red-capability and stay red; apply the fix to a separate fixed copy/source and keep the fixture marked as a fixture.
- [ ] The regression check or marked fixture proves the fix (green on the fixed source; red fixture still red on the seeded defect)
- [ ] All temporary probes/debug artifacts removed or moved out of deliverables; intentionally red fixtures remain labelled
- [ ] Root cause and evidence path recorded in the ticket/sheet/delivery record
- [ ] Sheet revision recorded if a design value/threshold changed in a signed sheet; informal work records the changed decision in the brief or task note (restoring a value the sheet already specifies needs neither)

## Done when

A tight red-capable loop was demonstrated, the failure was reproduced and minimised, the cause was confirmed by a one-variable probe, the fix is green on both the minimal and original scenarios, and the regression check and cause record exist.
