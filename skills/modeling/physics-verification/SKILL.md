---
name: physics-verification
description: "Physical verification discipline for modeling: authority by claim type, analytic calculations, simulation (FEA/CFD/thermal), prototype tests, inspection, assumptions, convergence, and margins. Use when a model must prove function beyond geometric validity (strength, stiffness, fatigue, thermal, flow, life, motion)."
---

# Physics Verification

Geometry passing its kernel checks does not prove the object works. This discipline assigns each physical claim the **right authority** and requires evidence that fits the claim.

## Applies when

Use when a requirement or claim involves physical function beyond geometric validity: strength, stiffness, buckling, fatigue, modal, thermal, flow, life, or motion. Work with no physical claim records `N/A — no physical claim` where physical verification would go; no simulation or test is required.

## Authority by claim type

| Claim | Primary evidence | Cross-check / gate |
| --- | --- | --- |
| Geometry validity, nominal dimensions, contacts | deterministic kernel + report contract | independent read-back |
| Fits, clearance, tolerance stack | kernel + [tolerance-stack](../tolerance-stack/SKILL.md) analytic/derived | inspection of produced part / gauge |
| Strength, stiffness, buckling, fatigue, modal, thermal, flow, life | analytic calculation or standard, then simulation where needed, then prototype test | hand calc sanity check; convergence; test correlation; factor of safety |
| Manufacturability / assembly | kernel + manual DFM/DFA checks + [manufacturing-checks](../manufacturing-checks/SKILL.md) | trial part / first-article inspection |
| Safety, regulatory compliance, trade-off acceptance | qualified human with standards and test evidence | never self-certified by the agent |
| Aesthetics, ergonomics, usability | human review against reference images/renders | structured visual review |

Every verification-plan row declares its `method` from the report schema (`kernel`, `derived`, `analytic`, `simulation`, `prototype`, `inspection`, `manual`). A non-kernel claim never wears the `kernel` label.

## Evidence requirements

- **Analytic**: formula/standard citation, unit check, input values with provenance, assumptions and validity limits, factor of safety/margin, and where it is recorded (sheet/report).
- **Simulation (FEA/CFD/thermal/kinematic)**: tool and version, geometry source and simplifications, material data provenance, load cases and boundary conditions, mesh convergence/quality, solver assumptions, results, factor of safety, and correlation with a hand calculation, standard, or physical test. A simulation run with unverified boundary conditions or material data is an assumption, not proof.
- **Prototype / physical test**: sample identity and process/orientation, test plan, acceptance criteria and load cases, measured values and uncertainty, pass/fail, correlation with the model, deviations and revision triggers. A prototype proves behavior for its build conditions, not all production.
- **Inspection / metrology**: instrument and method, calibration/uncertainty, datum reference frame, sample plan, measured values, pass/fail against the sheet threshold.

## Rules

- **Hand calc first.** Use closed-form/standard calculations for a sanity check before trusting a simulation; most errors come from boundary conditions, material data, and geometry simplification, not the solver.
- **Record assumptions.** Every assumption, simplifier, and missing input goes into the sheet's risk/assumption register; missing material/load data becomes an open question or a conservative assumption with a validation plan.
- **No fake precision.** Significant figures and tolerances reflect input uncertainty and solver/test resolution; report uncertainties and margins.
- **Safety margins from a source.** Factors of safety come from standards, the sheet, or a documented risk decision — never invented. Safety-critical claims need a qualified human sign-off.
- **Method honesty.** Record non-kernel checks in the report with their method and limitations; if a check cannot be performed, mark it unsupported/manual or open question.

## Done when

- When no physical claim exists, `N/A — no physical claim` is recorded and no simulation or test is invented.
- Every physical claim in the sheet or brief has a method, evidence record, assumptions, margin/factor of safety, and cross-check status.
- Simulation and prototype evidence include inputs, boundaries, convergence/uncertainty, and correlation/deviations.
- Unverified assumptions and missing data are in the risk/open-question register; safety-critical claims are gated on qualified human approval.
- For formal work, report `method` values match the sheet verification plan; informal work records the method in the brief/task record and produces a report only when formal evidence is claimed.

## Reference

- [model-verification/REPORT-FORMAT.md](../model-verification/REPORT-FORMAT.md): `method` values and `limitations`.
- [tolerance-stack](../tolerance-stack/SKILL.md) and [manufacturing-checks](../manufacturing-checks/SKILL.md): companion analytic and process evidence.
- [prototype-validation](../prototype-validation/SKILL.md): planning and recording physical validation evidence against the sheet.
