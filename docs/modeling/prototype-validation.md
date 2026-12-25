## What it does

`prototype-validation` plans and records physical validation of a model: what physical questions remain after kernel/simulation, a sample-build and measurement plan with acceptance criteria from the sheet, measured evidence with uncertainty, comparison to model predictions, and revision triggers. It produces `prototype`/`inspection` evidence for the verification plan.

Its defining constraint: physical results are evidence against a plan, never vibes. Each claim is PASS, FAIL, or INCONCLUSIVE, with uncertainty and traceable raw data; failed or mismatched results feed root-cause diagnosis and sheet revisions, not silent threshold tweaks.

## When to reach for it

You invoke this by typing `/prototype-validation`, and the agent won't reach for it on its own. Reach for it when fit, function, strength, printability, or assembly cannot be settled by kernel or simulation alone, after the engineering sheet exists.

| Situation | Where to go |
| --- | --- |
| Thresholds or requirements not yet fixed | [engineering-sheet](./engineering-sheet.md) |
| Purely geometric/measurable claim | [build-verify](./build-verify.md) |
| Simulation/analytic evidence before a test | [physics-verification](./physics-verification.md) |
| Test failed and root cause is unclear | [diagnosing-model](./diagnosing-model.md) |

## Plan, build, measure, correlate

The plan names sample quantity/process/orientation/lot, test setup/loads/safety stops, instruments/uncertainty/datum, sampling, acceptance thresholds from the sheet, and model predictions. Raw data and samples stay traceable; purchased tooling/production parts are one-way doors needing named human approval. Measurements compare actual values against thresholds and model predictions (deviation, direction, magnitude). A model mismatch updates the model or simulation assumptions; a product change goes through an engineering sheet revision.

## It's working if

- Every physical question has a plan, threshold source, and measured evidence with uncertainty, or an explicit reason it could not run.
- Every row is classified PASS/FAIL/INCONCLUSIVE; inconclusive has a next action.
- Failures/mismatches produce root-cause evidence and proper sheet/model/verifier revisions; no silent threshold lowering.
- Validation record and raw evidence paths are cited by delivery; limitations (conditions, sample size) are recorded.

## Where it fits

`prototype-validation` is the physical-evidence loop beside [build-verify](./build-verify.md) and under [physics-verification](./physics-verification.md). Its evidence feeds [deliver-model](./deliver-model.md) and sheet rows with method `prototype`/`inspection`.
