## What it does

`model-design` is the shared design-intent vocabulary for modeling: **governing parameters**, **datums**, **skeletons**, **interface seams**, **rebuild robustness**, **configurations**, **parameter sweeps**, and **deliberate simplifications**. It describes how to shape a model so one change propagates cleanly and verification stays meaningful.

Its defining constraint: a model is deep when many features and checks are driven by few governing parameters and datums through a robust rebuild path. A model whose edits touch unrelated copies is shallow.

## When to reach for it

Type `/model-design`, or the agent reaches for it automatically when designing or restructuring a model, choosing datums/parameter structure, handling variants, or diagnosing rebuild fragility. For the discipline of tolerance allocation, go to [tolerance-stack](./tolerance-stack.md).

## The vocabulary is the point

Prefer these terms; the project's established domain vocabulary wins when it is clearer. **Governing parameter** (a driving value from the sheet, brief, or requirements), **datum** (explicit reference geometry), **skeleton** (shared construction carrying datums/parameters), **interface seam** (mating contract between parts/subassemblies), **rebuild path** (dependency chain to the truth artifact), **rebuild robustness** (clean regeneration across the legal range), **configuration** (named parameter set regenerated from the same source), **parameter sweep** (rebuild + verify across ranges/edge cases), **deliberate simplification** (recorded reduction with impact). If a project already uses a different word for a concept, use the project's word and map it once.

## Principles

- Derive from governing parameters instead of duplicating numbers.
- Anchor features to explicit datums/skeletons, not fragile faces.
- Put the contract at interface seams and reference it from both sides.
- Test rebuild robustness with parameter sweeps at boundary values and configurations.
- Configurations are parameter sets, not copied models; each passes its own verification.
- Record simplifications and their check impact; never claim parametric intent on frozen geometry.

## It's working if

- Changing a governing requirement changes one source and derived dependents regenerate cleanly.
- Interfaces reference shared datum/frame contracts.
- A parameter sweep and configuration pass exist in verification evidence.
- Simplifications appear in the brief/sheet/report with affected checks marked.

## Where it fits

`model-design` is the vocabulary layer underneath [engineering-sheet](./engineering-sheet.md), [tolerance-stack](./tolerance-stack.md), and [build-verify](./build-verify.md). Its artifact-specific verification obligations live in [model-verification](./model-verification.md)'s profiles. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
