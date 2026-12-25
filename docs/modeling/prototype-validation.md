## What it does

`prototype-validation` plans and records physical validation of a model when a physical question remains after kernel or simulation: a sample-build and measurement plan with acceptance criteria from the engineering sheet or task acceptance, measured evidence with uncertainty, comparison to model predictions, and revision triggers. It produces `prototype`/`inspection` evidence for formal verification rows.

Its defining constraint: physical results are evidence against a plan, never vibes. Each claim is PASS, FAIL, or INCONCLUSIVE, with uncertainty and traceable raw data; failed or mismatched results feed root-cause diagnosis and revisions, not silent threshold tweaks. When no physical question exists, `N/A — no physical validation needed` is recorded and no test is planned.

## When to reach for it

You invoke this by typing `/prototype-validation`, and the agent won't reach for it on its own. Reach for it when fit, function, strength, printability, or assembly cannot be settled by kernel or simulation alone. Formal work needs a signed or trial-authorized [engineering sheet](./engineering-sheet.md) with verification rows; informal work plans against the design brief or task acceptance.

| Situation | Where to go |
| --- | --- |
| Thresholds or requirements not yet fixed | [engineering-sheet](./engineering-sheet.md) |
| Purely geometric/measurable claim | [build-verify](./build-verify.md) |
| Simulation/analytic evidence before a test | [physics-verification](./physics-verification.md) |
| Test failed and root cause is unclear | [diagnosing-model](./diagnosing-model.md) |

## Plan, build, measure, correlate

The plan names sample quantity/process/orientation/lot, test setup/loads/safety stops, instruments/uncertainty/datum, sampling, acceptance thresholds from the sheet or brief/task, and model predictions. Raw data and samples stay traceable; purchased tooling/production parts are one-way doors needing named human approval. Measurements compare actual values against thresholds and model predictions (deviation, direction, magnitude). A model mismatch updates the model or simulation assumptions; a product change in formal work goes through an engineering sheet revision, while informal work records the changed decision in the brief or task note. Informal results are exploratory evidence, not formal release proof.

## It's working if

- When no physical question applies, `N/A — no physical validation needed` is recorded and no plan is invented.
- Every physical question has a plan, threshold source (sheet or brief/task), and measured evidence with uncertainty, or an explicit reason it could not run.
- Every row is classified PASS/FAIL/INCONCLUSIVE; inconclusive has a next action.
- Failures/mismatches produce root-cause evidence and proper revisions; no silent threshold lowering; validation record and raw evidence paths are cited by delivery, with limitations recorded.

## Where it fits

`prototype-validation` is the physical-evidence loop beside [build-verify](./build-verify.md) and under [physics-verification](./physics-verification.md). Its evidence feeds [deliver-model](./deliver-model.md) and formal sheet rows with method `prototype`/`inspection`.
