## What it does

`model-review` runs a two-axis review of a modeling build: **Standards** (does it follow the repo's modeling conventions and avoid risky smells?) and **Sheet** (does it satisfy the signed engineering sheet?). Both axes run as independent sub-agents and are reported side by side.

Its defining constraint: the two axes are independent on purpose. A build can satisfy every convention while missing the sheet, or match the sheet nominally while hiding a silent simplification, stale artifact, or untraceable threshold. Neither axis masks the other.

## When to reach for it

Type `/model-review`, or the agent reaches for it automatically when asked to review a model, build, slice, or delivery package. Use `/build-verify` when you want the build driven to PASS; use this skill when you want an independent judgement on what exists.

| Situation | Axis to expect |
| --- | --- |
| Checking conventions, parameters, provenance, artifacts | Standards |
| Checking against requirements, dimensions, interfaces, checks | Sheet |
| Legacy build with no sheet | Standards only; Sheet skipped and noted |

## The two axes

**Standards** combines repo-documented conventions (modeling config, artifact profile, kernel adapter notes, `GLOSSARY.md`, ADRs) with a **modeling smell baseline**: hardcoded dimension, drifting parameter, unnamed part/datum, duplicated feature, fragile rebuild, silent simplification, stale artifact, untraceable threshold, orphan reference, fake precision, coverage gap, deliverable gap. Repo standards override; each smell is a judgement call, never a hard violation.

**Sheet** walks the signed sheet row by row: missing or partial requirements, dimensions, tolerances, interfaces, process constraints, and checks; unrequested scope creep; rows that look satisfied but rest on manual/unsupported methods, stale evidence, unresolved open questions, or unrecorded deviations. It also flags unverified claims and one-way-door risks.

## It's working if

- Findings cite a file/line, check id, or quoted sheet line.
- Hard document violations and judgement-call smells are labelled separately.
- The summary reports counts and worst issue per axis, with no cross-axis rerank.

## Where it fits

`model-review` is the review gate after [build-verify](./build-verify.md) and before [deliver-model](./deliver-model.md). It reads the [engineering sheet](./engineering-sheet.md), the report from [model-verification](./model-verification.md), and the artifact profiles.
