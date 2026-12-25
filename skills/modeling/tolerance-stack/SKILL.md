---
name: tolerance-stack
description: "Tolerance discipline for modeling: critical characteristics, tolerance stack-ups (worst-case and RSS), fits, thermal and measurement uncertainty, and inspectability. Use when allocating tolerances, checking fits or clearances, deriving thresholds, or resolving critical dimensions."
---

# Tolerance Stack

Nominal geometry can pass while the real assembly fails. This discipline makes **critical characteristics** explicit, computes **tolerance stack-ups**, and turns them into inspectable verification thresholds.

## Applies when

Use when the work has a toleranced critical characteristic, fit, clearance, or stack-up. Work with no toleranced characteristic (concept, visual, teaching, scene, or reference-only dimensions) records `N/A — no toleranced characteristic` where the tolerance section would go; do not compute stacks for reference dimensions. A formal engineering sheet pulls this skill only when a CTQ exists.

## Vocabulary

Prefer these terms; the project's established domain vocabulary wins when it is clearer.

**Critical characteristic (CTQ)**: a dimension, fit, or interface whose variation breaks function, safety, fit, or assembly. It links to the sheet/brief dimension ids and verification check ids when they exist. _Avoid_: "important size".

**Datum reference frame**: the datums and coordinate frame a CTQ is measured from; changes to the frame change the stack. _Avoid_: benchmark/origin.

**Tolerance stack-up**: the accumulation of contributing variations along a chain from datum to the CTQ. _Avoid_: tolerance sum (when it hides the chain).

**Worst-case**: sum of all contributor limits in the adverse direction; conservative and required for safety, legal, single-unit, and no-statistical-basis cases. _Avoid_: "maximum".

**RSS (root-sum-square)**: statistical combination assuming independent, random contributions; state distributions/confidence and justification. _Avoid_: using RSS to hide a real adverse stack.

**Fit**: clearance (gap), transition, or interference (press/shrink) as designed between mating parts. _Avoid_: "clearance" as a synonym for every fit.

**Measurement uncertainty**: the uncertainty of the measuring instrument/method (caliper, CMM, gauge) separate from the design tolerance.

**Inspectability**: whether a CTQ can be measured at the required tolerance, from the declared datum, with a named method and uncertainty. _Avoid_: "measure it after".

**Margin**: allowed gap/clearance minus the stack result; must be positive and meaningful, not zero-by-rounding.

## Method

1. **Identify CTQs** from the sheet's or brief's requirements, safety, fits, interfaces, motion, and manufacturing constraints. Give each a CTQ id, dimension ids, and check ids.
2. **Fix the datum reference frame and chain** for each CTQ. List every contributor: nominal, tolerance or uncertainty, distribution/assumption, and provenance (sheet/brief dimension id or indexed reference source).
3. **Choose the method explicitly**:
   - `worst-case` for safety/legal/single-unit/unknown distributions or when the budget must always hold;
   - `RSS` only when contributions are independent, random, and the distribution/confidence is stated; validate with worst-case where risk is high;
   - Monte Carlo for non-linear chains, documented with inputs and sample.
4. **Include real-world contributors**: thermal expansion (`ΔL = α · L · ΔT` with material source and temperature range), elastic/bolting deflection, bearing play/preload, gear backlash, coating/plating/anodizing thickness, shrinkage/moisture, and measurement uncertainty. Do not silently drop any contributor; list excluded ones as assumptions/questions.
5. **Compute result vs allowed budget.** If margin is negative or weak, revise dimensions/tolerances/process in the sheet (with user approval) or record a risk/open question. Derive verification thresholds with their formula and inputs so `threshold_source` resolves; state whether thresholds are worst-case limits or statistical.
6. **Make each CTQ inspectable.** Name the measuring method, datum, uncertainty, and sample (first-article, 100%, sampling) or a functional gauge/fit test. If it cannot be measured at tolerance, redesign the annotation/gauge or record the limitation.

## Rules

- Never invent tolerances. A dimension without a tolerance source becomes an open question in the sheet.
- Tolerance tighter than process capability or the kernel's read-back precision is fake precision: state the allowance or loosen to capability.
- Safety, legal, or safety-critical characteristics use worst-case unless validated otherwise, and require qualified human approval.
- Thresholds derived from a stack-up carry their formula/inputs in the sheet and are reported with method `analytic`/`derived`/`inspection`, never `kernel`.
- Verification of a stack claim needs either inspection evidence (measured CTQs) or an analytic calculation record; nominal geometry alone does not prove a fit.

## Done when

- When no toleranced characteristic exists, `N/A — <reason>` is recorded and no stack is invented.
- Every CTQ has a datum frame, contributor list with sources, method (worst-case/RSS/Monte Carlo), result, margin, and resulting sheet threshold.
- Thermal/deflection/coating/measurement uncertainty contributors are included or explicitly excluded with justification.
- Each CTQ has an inspectability method with uncertainty or a recorded limitation.
- Open questions are raised for missing tolerances/process data; derived rules are recorded in the sheet for formal work or the brief/task record for informal work, and in the report when formal.

## Reference

- [engineering-sheet/ENGINEERING-SHEET-FORMAT.md](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md): critical characteristics and tolerance stack section.
- [physics-verification](../physics-verification/SKILL.md): evidence classes and margins.
