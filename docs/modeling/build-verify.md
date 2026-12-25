## What it does

`build-verify` executes one modeling slice through the **closed loop**: build the geometry with the declared kernel skill, run the deterministic verifier, read the report and renders, fix, and rerun until PASS. Completion is adjudicated by the verifier; a prose claim never counts.

## When to reach for it

You invoke this by typing `/build-verify`, and the agent won't reach for it on its own. Reach for it after a signed [engineering-sheet](./engineering-sheet.md) exists, when you want a slice taken to verified PASS with evidence.

## Prerequisites

[setup-modeling-skills](./setup-modeling-skills.md) has written the modeling config and proved the verifier loop live; the slice's dimensions and check ids come from the signed sheet. A ticket is optional: without one, take a slice from the sheet's verification plan groups.

## The loop

A slice is one feature, part, or interface taken to full verification PASS, not all sketches first. On FAIL, the report's check id, expected vs actual, and location drive the next change. Lowering a sheet threshold is a revision, not a fix. On PASS, the truth artifact must rebuild from the documented command and the renders plus report must exist at their configured paths. A stubborn failure follows the diagnosis gate: no hypothesis until a command already goes red on the symptom, then minimise and change one variable at a time. Checks the kernel adapter marks manual or unsupported are recorded honestly, not counted as kernel passes.

## It's working if

- The report says `pass`, renders exist, and the artifact rebuilds from a clean run.
- Failed attempts name the check id and location rather than describing the model vaguely.
- Fixture runs use the verifier's override flags and never overwrite green evidence.
- Thresholds in the sheet stay unchanged unless a revision was approved.

## Where it fits

`build-verify` is the execution chain step after [engineering-sheet](./engineering-sheet.md). It drives [model-verification](./model-verification.md)'s loop and hands evidence to review and delivery. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
