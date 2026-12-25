## What it does

`model-intake` is the on-ramp for starting from an existing model: legacy STEP, mesh, scan, DCC scene, or inherited parametric source. It preserves the source with a hash, establishes units/scale/frame/naming and a measured baseline, separates as-built from target, and chooses frozen-model edit, parametric rebuild, or hybrid with the tradeoffs recorded.

Its defining constraint: an existing model is evidence, not design intent. Imported geometry carries no history or constraints, so its baseline is recorded as `measured` truth and its limitations are explicit.

## When to reach for it

You invoke this by typing `/model-intake`, and the agent won't reach for it on its own. Reach for it before [engineering-sheet](./engineering-sheet.md) whenever the work modifies or rebuilds existing geometry, repairs a part, or starts from reverse-engineered geometry.

## Prerequisites

[setup-modeling-skills](./setup-modeling-skills.md) has configured the modeling workspace and a kernel skill is available for inspect/measure/read-back. References may be prepared with [ref-intake](./ref-intake.md).

## Baseline and strategy

The baseline record captures validity (watertight/manifold/shells), units, frame, part naming, measurements, tool version, and read-back mode. Dimensions whose only source is the existing model or its comments are measured baseline/regression values, not design derivation. The strategy table compares frozen edit (small change, fragile), parametric rebuild (variants and interfaces, cost/time, drift risk), and hybrid (frozen internals, rebuilt interfaces). A hard-to-reverse choice gets an ADR; a one-way-door decision needs explicit human approval.

## It's working if

- Source hash and original path are recorded; originals are untouched.
- Baseline measurements, units/frame/naming, tool version, and read-back limitations exist.
- As-built vs target deltas, conflicts, and gaps are open questions.
- The strategy and its consequences are recorded, with one-way-door approvals by name.

## Where it fits

`model-intake` is an on-ramp before [engineering-sheet](./engineering-sheet.md), alongside [ref-intake](./ref-intake.md). Its outputs feed [model-design](./model-design.md) for parameter/datum structure and [build-verify](./build-verify.md) for baseline regression checks. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
