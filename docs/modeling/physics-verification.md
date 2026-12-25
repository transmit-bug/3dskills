## What it does

`physics-verification` is the discipline for proving physical function beyond geometric validity: strength, stiffness, buckling, fatigue, modal, thermal, flow, life, motion. It assigns **authority by claim type** — kernel for geometry, analytic/standard calculation for simple physics, simulation for complex physics with assumptions and convergence, prototype test for physical evidence, inspection for produced parts, qualified human for safety and trade-off acceptance.

Its defining constraint: a geometry kernel cannot decide whether a part breaks, overheats, or lasts. Simulation alone is not proof; assumptions, boundary conditions, and material data are where errors live.

## When to reach for it

Type `/physics-verification`, or the agent reaches for it automatically when a requirement involves loads, temperature, flow, vibration, life, or motion. For fitting/tolerance evidence, use [tolerance-stack](./tolerance-stack.md); for report schema and method fields, use [model-verification](./model-verification.md).

## Evidence classes

- **Analytic**: formula/standard, unit check, input provenance, assumptions, margin/factor of safety.
- **Simulation**: tool/version, geometry source and simplifications, material provenance, load cases/boundary conditions, mesh convergence, assumptions, results, margin, cross-check with hand calc or test.
- **Prototype/test**: sample identity/process, test plan, acceptance criteria, measured values/uncertainty, correlation with model, deviations.
- **Inspection**: instrument/method/uncertainty, datum, sample plan, measured values against sheet thresholds.

## Rules

- Hand calc first as a sanity check; record assumptions and simplifications in the sheet risk register.
- No fake precision; significant figures reflect input uncertainty and test/solver resolution.
- Factors of safety come from standards, the sheet, or a documented risk decision; safety-critical claims need qualified human sign-off.
- Report checks carry their true `method` and limitations; unverified claims are recorded as open questions/assumptions, never as PASS.

## It's working if

- Every physical claim has a method, evidence record, assumptions, margin, and cross-check status.
- Simulations/prototypes include inputs, boundaries, convergence/uncertainty, and correlation/deviations.
- Unverified assumptions are in the risk/open-question register; safety-critical claims are gated on human approval.
- Report `method` values match the sheet's verification plan.

## Where it fits

`physics-verification` is the evidence-class vocabulary underneath [engineering-sheet](./engineering-sheet.md), [tolerance-stack](./tolerance-stack.md), and [build-verify](./build-verify.md). Artifact profiles live in [model-verification](./model-verification.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
