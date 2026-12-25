## What it does

`model-review` judges a modeling build on two independent axes: **Standards** (does it follow the repo's documented modeling conventions and avoid untraceable-risk smells?) and **Sheet** (does it faithfully satisfy the signed or trial-authorized engineering sheet?). In a formal review the axes run in parallel and are reported side by side; otherwise the skill degrades to a lightweight read-only review.

Its defining constraint: the two axes are independent because a build can satisfy every convention while missing the sheet, or match the sheet nominally while hiding a silent simplification, stale artifact, or untraceable threshold. Neither axis masks the other, and missing config or sheet is never itself a finding.

## When to reach for it

Type `/model-review`, or the agent reaches for it automatically when asked to review a model, build, slice, or delivery package. Use [build-verify](./build-verify.md) to drive a build to acceptance; use this skill when you want an independent judgement on what exists.

| Situation | Review |
| --- | --- |
| Signed or trial-authorized sheet and modeling config exist | Full two-axis review; a trial sheet is reviewed within its authorized scope with approvals pending |
| Informal work, or no modeling config or no signed/trial-authorized sheet | Lightweight read-only review: concrete observations and suggestions, Sheet axis skipped, no missing-config/sheet finding |

## The two axes

**Standards** applies the repo's own documented modeling conventions first and treats the modeling smell baseline as prompts for judgement-call findings, never hard violations. The [skill](../../skills/modeling/model-review/SKILL.md) owns the baseline and the documented-breach distinction.

**Sheet** walks the signed or trial-authorized sheet for missing or partial requirements, scope creep, and rows that look satisfied but rest on manual/unsupported methods, stale evidence, unresolved questions, or unrecorded deviations. A trial sheet with pending human confirmation keeps approvals listed as pending, not missing.

## It's working if

- Findings cite a file/line, check id, or quoted sheet line; full reviews keep the axes separate and label judgement calls apart from documented violations.
- A trial-authorized sheet is reviewed within its authorized scope; the Sheet-skip note appears when no sheet exists.
- Lightweight reviews give useful observations from existing files without inventing conventions or reporting missing config/sheet as findings.

## Where it fits

`model-review` is the independent review gate for formal builds after [build-verify](./build-verify.md) and before [deliver-model](./deliver-model.md), and a read-only check in informal work. It reads the [engineering sheet](./engineering-sheet.md), the [model-verification](./model-verification.md) report contract, and the artifact profiles.
