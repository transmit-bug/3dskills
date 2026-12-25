## What it does

`tolerance-stack` is the tolerance discipline for modeling: identify **critical characteristics (CTQs)**, define datum reference frames, compute **tolerance stack-ups** (worst-case or RSS/Monte Carlo), include thermal/deflection/coating/measurement uncertainty, allocate margins, and make each CTQ **inspectable**.

Its defining constraint: nominal geometry does not prove a fit. A tolerance claim needs a stated chain, method, contributing sources, and an inspection or calculation record. Work with no toleranced characteristic records `N/A — no toleranced characteristic` and does not invent a stack.

## When to reach for it

Type `/tolerance-stack`, or the agent reaches for it automatically when allocating tolerances, checking fits/clearance budgets, deriving thresholds, or resolving critical dimensions. For the overall verification contract (report fields, check methods), use [model-verification](./model-verification.md).

## Method and rules

- Worst-case is required for safety, legal, single-unit, or unknown-distribution characteristics. RSS needs stated independence/distributions/confidence; Monte Carlo needs documented inputs.
- Contributors include thermal expansion, deflection/preload, bearing play, gear backlash, coating/plating thickness, shrinkage, and measurement uncertainty; excluded contributors are listed as assumptions/questions.
- Never invent a tolerance: missing source becomes an open question. Tolerance tighter than process capability or kernel read-back precision is fake precision.
- Derived thresholds carry formula + inputs and use `analytic`/`derived`/`inspection` methods, never `kernel`.
- Each CTQ needs a measuring method (caliper/CMM/gauge/fit test), datum, uncertainty, and sample plan, or a recorded limitation.

## It's working if

- When no CTQ applies, `N/A — <reason>` is recorded and no stack is invented.
- Every CTQ has a stack table, method, contributors with sources, result, margin, and threshold.
- Inspection evidence or calculation record exists for stack claims.
- Open questions capture missing tolerances/process data; safety-critical characteristics use worst-case and qualified human approval.

## Where it fits

`tolerance-stack` is the vocabulary layer under [engineering-sheet](./engineering-sheet.md), feeding the critical characteristics/tolerance stack section and verification plan when a CTQ exists. It pairs with [physics-verification](./physics-verification.md) for physical evidence and [manufacturing-checks](./manufacturing-checks.md) for process capability. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
