---
name: model-design
description: "Design-intent vocabulary for modeling: governing parameters, datums, interface seams, rebuild robustness, and configurations. Use when designing or restructuring a model, choosing datums or parameter structure, handling variants, or when another skill needs this vocabulary."
---

# Model Design

Design models with explicit **design intent**: a small set of governing parameters and datums drives a large amount of geometry and verification behind a clean rebuild path. Use this language and these principles wherever a model is designed or restructured. The aim is leverage for every change, locality for maintainers, and repeatable verification.

## Glossary

Prefer these terms; the project's established domain vocabulary wins when it is clearer. Consistent language is the point. If a project already uses a different word for one of these concepts, use the project's word and map it once rather than renaming its glossary.

**Design intent**: what must remain true across edits — function, interfaces, constraints, provenance — as opposed to incidental construction detail. _Avoid_: "the shape", "the geometry" when you mean intent.

**Governing parameter**: one of the smallest set of driving values/decisions taken from the engineering sheet or requirements; every other dimension derives from them or from references. _Avoid_: variable (when it is just a driving decision), magic number.

**Datum**: explicit reference geometry (plane, axis, point, or frame) that anchors position, orientation, and tolerances. _Avoid_: origin (when it is implicit or ambiguous).

**Skeleton**: the shared construction (master sketch, reference geometry, datum set) that carries datums and governing parameters into features and parts. _Avoid_: base feature.

**Interface seam**: the place where a part or subassembly's contract lives: mating dimensions, tolerances, coordinate frame, loads, and motion envelope. Changing one side should not silently break the other. _Avoid_: boundary, joint (when you mean the contract).

**Rebuild path**: the ordered dependency chain from source parameters and datums to the truth artifact, including every derived feature. _Avoid_: feature tree (too tool-specific).

**Rebuild robustness**: the model regenerates cleanly and passes verification across the legal parameter/configuration range, without topology, constraint, or boolean failures. _Avoid_: "it opens".

**Configuration**: a named variant defined by a parameter set that regenerates from the same source and passes its own verification. _Avoid_: copy, fork (unless the decision is explicitly to fork).

**Parameter sweep**: running rebuild and verification across the range/edge cases of governing parameters or configurations (nominal, min, max, boundary values). _Avoid_: "testing a few values".

**Deliberate simplification**: a recorded reduction of the model (threads, bearings, motors, fasteners, mesh detail, internal structure) with its impact and the checks marked manual/unsupported. _Avoid_: shortcut, approximation (when it is not recorded).

**Deep model**: many features and checks driven by few governing parameters and datums through a robust rebuild path; edits and verification concentrate in one place. **Shallow model**: hardcoded geometry and copy-pasted variants with no rebuild path. _Avoid_: using "deep" for complexity.

## Principles

- **Derive, don't duplicate.** Pick the governing parameter set first; derive every dependent dimension from it or from a cited reference. One source per governing value.
- **Anchor to datums.** Build features and inspection frames from explicit datums/skeletons rather than fragile faces, edges, or implicit origins.
- **Put the contract at the seam.** For assemblies and multi-part scenes, define the interface seam (mating dims, tolerance, frame, clearance/motion) once and reference it from both sides.
- **Design for rebuild robustness.** Prefer simple, robust construction over clever feature chains. Test with a parameter sweep at nominal and boundary values; a model that only rebuilds at today's values is fragile.
- **Configurations are parameter sets, not copies.** Define variants in a table/source of truth and verify each against its sheet/profile.
- **Record simplifications.** A simplification the sheet does not see becomes a false PASS; mark affected checks and assumptions.
- **Frozen edits do not create design intent.** Editing imported STEP/mesh geometry may be the right call; say it is frozen, record the limits, and do not claim parametric robustness it does not have.
- **Depth is leverage at the interface.** If changing one requirement touches many unrelated features or copies, the model is shallow: pull the value into a governing parameter or datum and derive.

## Relationships

- **Design intent** is carried by **governing parameters**, **datums**, and **interface seams**.
- A **skeleton** carries **datums** and **governing parameters** along the **rebuild path**.
- **Rebuild robustness** is demonstrated by **parameter sweeps** across **configurations**.
- A **deep model** turns few **governing parameters** into many verified features; a **shallow model** repeats them.

## Going deeper

- Tolerance allocation and stack-ups: [tolerance-stack](../tolerance-stack/SKILL.md).
- Commitment document that fixes parameters, datums, and checks: [engineering-sheet](../engineering-sheet/SKILL.md).
- Artifact profiles and what each profile must verify: [PROFILES.md](../model-verification/PROFILES.md).
