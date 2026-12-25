---
name: build-verify
description: "Build a modeling slice and run its deterministic verifier in a tight loop until PASS, with renders and report evidence."
disable-model-invocation: true
---

# Build and Verify

Execute one modeling slice through the **closed loop**: build -> deterministic verifier -> read report and renders -> fix -> rerun. PASS is adjudicated by the verifier, never by a prose claim.

## Preconditions

- Engineering sheet exists and is signed or explicitly authorized for the trial (if not, tell the user to run `/engineering-sheet`).
- Modeling config, reference directory, and verifier command exist (if not, tell the user to run `/setup-modeling-skills`).
- The slice comes from a ticket if one exists; otherwise take one slice from the sheet's verification plan groups. Every slice has acceptance criteria and check ids from the sheet.

## Process

1. **Read the slice.** Identify the sheet rows (dimensions, interfaces, tolerances, verification-plan checks) and any `ref/` entries the slice depends on. Confirm every referenced file exists; if a reference is missing, stop and raise it.
2. **Confirm the loop is red-capable.** If the verifier command is missing or is not wired to this slice's checks, call the Skill tool with `model-verification` and build the verifier first, following the artifact profile ([PROFILES.md](../model-verification/PROFILES.md)) and kernel adapter contract. A verifier that cannot fail on a seeded defect is not a gate. To exercise a fixture without touching green evidence, use the verifier's `--model`, `--out-dir`, and `--report` overrides.
3. **Build one vertical slice.** A slice is one feature, part, or interface taken to full verification PASS, not "all sketches then all features". A preserved/frozen assembly verified unchanged counts as one slice when the sheet covers it as one deliverable and no geometry edits are requested; otherwise split by feature or interface. Write the modeling source through the declared kernel skill with design intent from `model-design` (governing parameters, datums, interface seams), and keep dimensions parameterized from sheet values where the source supports it.
4. **Run the verifier** headless. Read the report: failing check ids, expected vs actual, locations, and the renders. On FAIL:
   - when the sheet revision changes a check threshold or expected value, update the verifier's check table/constants in the same slice before rerunning; the report's `sheet.sha256` proves freshness only after a rerun;
   - change the geometry or parameters the report points at;
   - never lower a sheet threshold to pass (that needs a sheet revision);
   - if a check is marked manual/derived/analytic/simulation/prototype/inspection/unsupported by the kernel adapter, verify or record the evidence according to its `method` — fits, tolerance stack, and inspection evidence use `tolerance-stack`; analytic/simulation/prototype physical claims use `physics-verification`; DFM/process/deliverable checks use `manufacturing-checks`; the report contract lives in `model-verification` — rather than pretending a kernel pass;
   - if failures resist a direct fix, call the Skill tool with `diagnosing-model` and follow its tight-loop gate.
5. **On PASS, collect evidence.** Confirm `report.json` has `status: pass`, every check passes with its `method` and `threshold_source`, the renders exist at configured paths, and the truth artifact exists. Rebuild the artifact from the documented command and confirm the result matches; don't rely on a stale output. When the profile requires drawing/BOM/export deliverables, produce and read them back now. Record the sheet revision/hash in the report so a stale report cannot outlive a sheet edit.
6. **Close the slice.** Call the Skill tool with `model-review` for the two-axis review when the build is ready for review. Record the evidence paths and outcome in the slice ticket, or in the sheet revision log when no ticket exists. Report deviations from the sheet as revision requests rather than silent drift.

## Done when

- The verifier exits `0` and the report's `status` is `pass`.
- Renders and report exist at the configured paths; every check has a threshold source.
- The truth artifact exists and reproduces from the documented rebuild command.
- The slice records the evidence paths and PASS verdict.

## Failure output

When the slice cannot reach PASS, report the failing check ids, what the verifier measured versus expected, the location, and what was tried. Do not report the slice as done.
