---
name: model-intake
description: "Intake an existing, legacy, scanned, or as-built model: baseline, as-built vs target, and frozen-edit vs parametric-rebuild strategy."
disable-model-invocation: true
---

# Model Intake

Starting from an existing model (legacy STEP, mesh, scan, or inherited parametric source) is not the same as designing greenfield. This skill preserves the source, establishes a **measured baseline**, separates as-built from target, and chooses how much design intent to restore.

## Preconditions

- Modeling config and reference directory exist; if not, tell the user to run `/setup-modeling-skills`.
- Kernel skill available for inspect/measure/read-back; if not, ask the user to install or name it.
- When references also need gathering, tell the user to run `/ref-intake`.

## Process

1. **Preserve and identify.** Record the source path, version/date, and sha256; leave the original untouched. Copy the intake source into a workspace intake location if it will be edited. Classify it: parametric source, frozen B-rep/STEP, mesh/STL, scan/point cloud, DCC scene, or mixed. Record what the format no longer carries (history tree, constraints, tolerances, materials, metadata).
2. **Normalize and measure.** Establish units, scale, coordinate frame/orientation, and part naming using the kernel skill's inspect/measure commands. Run validity checks: watertight/manifold, boundary/non-manifold edges, shells/mixed bodies, self-intersections, degenerate faces. Record tool/version and whether read-back is geometric or structural-only.
3. **Write the baseline record.** Put the intake report in the feature directory (`model-intake.md` for local markdown) and measured baseline data (`ref/measurements/<name>-baseline.json` with source `measured from model <path>@<hash>`, date, tool, method). Dimensions whose only source is the existing model or its comments are `measured` baseline/regression values, not design derivation; say so.
4. **Separate as-built from target.** Compare the baseline with references (`ref-intake.md`) and the stated requirements: list deltas, stale/unknown features, conflicts, missing data, and questions. Record whether the goal is reverse engineering, modification, repair, or a rebuild to new requirements.
5. **Choose the strategy** with the tradeoffs on the table:

   | Strategy | Use when | Main risk |
   | --- | --- | --- |
   | Verify existing baseline (no change) | Existing model is canonical; only regression/verification needed | Drift from sheet/refs if baseline is stale; no rebuild claims |
   | Frozen-model edit | Small change, no design intent needed, source is usable | Fragile edits, lost intent, hard to parametrize |
   | Parametric rebuild | New variants, repeated features, tolerance/interface ownership needed | Cost/time; risk of drift from baseline |
   | Hybrid | Keep frozen internals; rebuild interfaces/datums/outer shell | Two sources of truth unless interfaces are fixed |

   Record the decision and its consequences. Record an ADR when the choice is hard to reverse, surprising, and a real tradeoff. A one-way-door decision (tooling, purchase, production release) needs explicit human approval.
6. **Hand off.** Provide inputs for the user's next `/engineering-sheet` (baseline dimensions with `measured` provenance, open questions, simplifications); call the Skill tool with `model-design` for governing parameters, datums, and interface seams to introduce; and list baseline checks for `/build-verify` as regression.

## Done when

- Source preserved with hash; units, scale, frame, and naming established.
- Validity, baseline measurements, tool version, read-back mode, and limitations recorded.
- As-built vs target deltas, conflicts, and gaps listed as open questions.
- Strategy chosen and recorded; one-way-door decisions approved by a named human where needed.
- Baseline checks for regression are listed.
