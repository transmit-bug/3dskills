---
name: build-verify
description: "Build a modeling slice and close its feedback loop: existing commands, renders, and human or script acceptance by default; the deterministic verifier loop when formal verification is claimed."
disable-model-invocation: true
---

# Build and Verify

Build one modeling slice and iterate until its acceptance holds. The loop's authority follows the work's claim:

- **Informal work (default):** use the project's existing build/check commands, render comparison, scripts, human acceptance, or an explanation check. Do not claim formal PASS.
- **Formal verification:** when the work needs a deterministic PASS (manufacturing or production delivery, safety/regulatory, signed handoff, or the user asks for formal verification), drive the deterministic verifier loop with report and renders. PASS is adjudicated by the verifier, never by a prose claim.

## Preconditions

- Read the slice and its acceptance from the ticket, design brief, engineering sheet, or the user's task. If no acceptance is stated, propose one or ask.
- Informal work needs no signed sheet, modeling config, or verifier. Use the existing source, toolchain, and commands.
- Formal verification needs a signed or trial-authorized engineering sheet, modeling config with the release fields, reference locations, and a verifier command. If missing, tell the user to run `/engineering-sheet` or `/setup-modeling-skills` for the missing pieces.

## Process

1. **Read the slice.** Identify the requirements, dimensions, interfaces, or acceptance criteria the slice must satisfy and any references it depends on. If a required reference is missing, stop and raise it.
2. **Confirm the loop can fail on the claim.** Informal: name the command, render comparison, script, or human check that will show the slice failing now or on a seeded defect. Formal: if the verifier is missing or not wired to this slice's checks, call the Skill tool with `model-verification` and build it first, following the artifact profile and kernel adapter contract. A verifier that cannot fail on a seeded defect is not a gate. To exercise a fixture without touching green evidence, use its `--model`, `--out-dir`, and `--report` overrides when available.
3. **Produce one vertical slice.** A slice is one feature, part, interface, or explainable result taken to acceptance, not "all sketches then all features". A preserved/frozen assembly verified unchanged counts as one slice when the sheet or brief covers it as one deliverable and no geometry edits are requested; otherwise split by feature or interface. When the slice produces geometry, write the modeling source through the declared kernel skill with design intent from `model-design` (governing parameters, datums, interface seams), and keep dimensions parameterized from the sheet, brief, or task where the source supports it. For an explanation, teaching, or analysis slice, the artifact is the explanation, demo, or document judged by the declared check; no kernel source is required.
4. **Run the loop and fix failures.**
   - Informal: run the declared build/check/render command or review; on failure, change the geometry, parameters, or explanation the failure points at and rerun. A threshold or acceptance change is a decision recorded in the brief/task note, not a silent tweak.
   - Formal: run the verifier headless and read the report: failing check ids, expected vs actual, locations, and renders. On FAIL, update the verifier's check table/constants when a sheet revision changes them before rerunning; change the geometry or parameters the report points at; never lower a sheet threshold to pass. For checks marked manual/derived/analytic/simulation/prototype/inspection/unsupported, record evidence according to the method using `tolerance-stack`, `physics-verification`, or `manufacturing-checks`; the report contract lives in `model-verification`. Record the sheet revision/hash in the report so a stale report cannot outlive a sheet edit.
   - For a stubborn failure, call the Skill tool with `diagnosing-model` and follow its tight-loop gate.
5. **Collect evidence on acceptance.**
   - Informal: record what was run or reviewed, the result, any render or script output, and known limitations. No fixed report is required.
   - Formal: confirm the report has `status: pass`, every check passes with its `method` and `threshold_source`, the renders exist at configured paths, and the truth artifact exists. Rebuild the artifact from the documented command and confirm the result matches; don't rely on a stale output. Produce and read back drawing/BOM/export deliverables when the profile requires them.
6. **Close the slice.** Record the evidence path and outcome in the slice ticket, brief, sheet revision log, or task note. For formal work ready for review, call the Skill tool with `model-review` for the two-axis review. Report deviations as revision or decision requests rather than silent drift.

## Done when

- **Informal:** the declared acceptance was observed and its evidence (command output, render review, script result, human acceptance, or explanation check) is recorded; the artifact, demo, or explanation exists at the expected location; no formal PASS is claimed.
- **Formal:** the verifier exits `0` and the report's `status` is `pass`; renders and report exist at the configured paths; every check has a threshold source; the truth artifact exists and reproduces from the documented rebuild command; the slice records the evidence paths and PASS verdict.

## Failure output

When the slice cannot reach acceptance, report the failing check id or observed mismatch, what was measured or reviewed versus expected, the location when known, and what was tried. Do not report the slice as done.
