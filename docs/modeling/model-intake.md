## What it does

`model-intake` is the on-ramp for starting from an existing model: legacy STEP, mesh, scan, DCC scene, or inherited parametric source. It preserves the source with a hash, establishes units/scale/frame/naming and validity, produces a short inventory by default or a measured baseline when values are load-bearing, separates as-built from target when the work changes, and chooses frozen-edit, parametric-rebuild, or hybrid strategy.

Its defining constraint: an existing model is evidence, not design intent. Imported geometry carries no history or constraints, so its baseline is recorded as `measured` truth and its limitations are explicit.

## When to reach for it

You invoke this by typing `/model-intake`, and the agent won't reach for it on its own. Reach for it when starting from existing geometry, before changing, rebuilding, or writing a formal sheet. A short inventory is enough when you only need to understand the model; a measured baseline and strategy are for changes or formal sheets. No setup or reference directory is required.

## Baseline and strategy

The default record is a short source inventory: path/hash, units/frame/naming, key dimensions or bounds, validity summary, tool, read-back mode, and limitations. Measured baseline data is written when the values are load-bearing for a change, a formal sheet, or delivery, or when the user asks; dimensions whose only source is the existing model are baseline/regression values, not design derivation. When the work changes the model, the strategy table compares frozen edit (small change, fragile), parametric rebuild (variants and interfaces, cost/time, drift risk), and hybrid (frozen internals, rebuilt interfaces). A hard-to-reverse choice gets an ADR; a one-way-door decision needs explicit human approval.

## It's working if

- Source hash and original path are recorded; originals are untouched.
- The inventory exists by default, or measured baseline data exists when load-bearing; units/frame/naming, validity, tool version, and read-back limitations are recorded.
- When the work changes the model, as-built vs target deltas, conflicts, and gaps are open questions, the strategy and consequences are recorded, and one-way-door approvals are by name.
- The next skill (`/engineering-sheet` or `/build-verify`) is named for the user.

## Where it fits

`model-intake` is an on-ramp before [engineering-sheet](./engineering-sheet.md), alongside [ref-intake](./ref-intake.md). Its outputs feed [model-design](./model-design.md) for parameter/datum structure and [build-verify](./build-verify.md) for baseline regression checks. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
