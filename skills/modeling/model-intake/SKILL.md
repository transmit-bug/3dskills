---
name: model-intake
description: "Intake an existing, legacy, scanned, or as-built model: short inventory, optional measured baseline, as-built vs target, and frozen-edit vs parametric-rebuild strategy."
disable-model-invocation: true
---

# Model Intake

Starting from an existing model (legacy STEP, mesh, scan, or inherited parametric source) is not the same as designing greenfield. This skill preserves the source, establishes what the existing model is, separates as-built from target when it matters, and chooses how much design intent to restore.

## Preconditions

- No setup is required. Use the kernel skill or tool available for inspect/measure/read-back; if none is available, ask the user to install or name it.
- Read `docs/agents/modeling.md` and reference locations when they exist; they are not required for an inventory.
- When references also need gathering, tell the user to run `/ref-intake`.

## Process

1. **Preserve and identify.** Record the source path, version/date, and sha256; leave the original untouched. Copy the intake source into a workspace intake location only if it will be edited. Classify it: parametric source, frozen B-rep/STEP, mesh/STL, scan/point cloud, DCC scene, or mixed. Record what the format no longer carries (history tree, constraints, tolerances, materials, metadata).
2. **Normalize and inspect.** Establish units, scale, coordinate frame/orientation, and part naming using the kernel skill's inspect/measure commands. Run validity checks: watertight/manifold, boundary/non-manifold edges, shells/mixed bodies, self-intersections, degenerate faces. Record tool/version and whether read-back is geometric or structural-only.
3. **Write the record.**
   - Default (informal work, or when no change is being planned yet): a short **source inventory** in the feature directory or conversation: source path/hash, units/frame/naming, key dimensions or bounds, validity summary, tool, read-back mode, and limitations.
   - Measured baseline data (`<reference-dir>/measurements/<name>-baseline.json`, using `ref/` only when that is the configured reference home; source `measured from model <path>@<hash>`, date, tool, method) only when the values are load-bearing for a change, a formal engineering sheet, or delivery, or when the user asks. Place it in the configured reference directory when one exists; otherwise keep it with the intake record or the repo's notes location. Resolve paths from the tracker/repo convention, with `.scratch/<feature-slug>/` as the local fallback.
   - Dimensions whose only source is the existing model or its comments are `measured` baseline/regression values, not design derivation; say so.
4. **Separate as-built from target.** When changing or rebuilding, compare the baseline with references (`ref-intake.md`) and the stated requirements: list deltas, stale/unknown features, conflicts, missing data, and questions. Record whether the goal is reverse engineering, modification, repair, or a rebuild to new requirements. For a simple inventory, note that no target comparison was requested.
5. **Choose the strategy** with the tradeoffs on the table when the work will change the model:

   | Strategy | Use when | Main risk |
   | --- | --- | --- |
   | Verify existing baseline (no change) | Existing model is canonical; only regression/verification needed | Drift from sheet/refs if baseline is stale; no rebuild claims |
   | Frozen-model edit | Small change, no design intent needed, source is usable | Fragile edits, lost intent, hard to parametrize |
   | Parametric rebuild | New variants, repeated features, tolerance/interface ownership needed | Cost/time; risk of drift from baseline |
   | Hybrid | Keep frozen internals; rebuild interfaces/datums/outer shell | Two sources of truth unless interfaces are fixed |

   Record the decision and its consequences. Record an ADR when the choice is hard to reverse, surprising, and a real tradeoff. A one-way-door decision (tooling, purchase, production release) needs explicit human approval.
6. **Hand off.** Provide the inventory or baseline, open questions, and simplifications for the next step: a design brief or engineering sheet (tell the user to run `/engineering-sheet`), or build slices (tell the user to run `/build-verify`). Call the Skill tool with `model-design` when governing parameters, datums, or interface seams need to be introduced. List baseline checks for regression when the work changes or verifies the model.

## Done when

- Source preserved with hash; units, scale, frame, and naming established.
- The record exists: short inventory by default, or measured baseline data when load-bearing; validity, tool version, read-back mode, and limitations recorded.
- When the work changes the model, as-built vs target deltas, conflicts, and gaps are listed as open questions, and the strategy is chosen and recorded; one-way-door decisions have named human approval where needed.
- Baseline checks for regression are listed when needed, and the next skill is named for the user.
