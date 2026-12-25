## What it does

`build-verify` builds one modeling slice and closes its feedback loop at the depth the work's claim requires. Informal work uses existing commands, render comparison, scripts, human acceptance, or explanation checks; formal verification uses the deterministic verifier loop with report and renders. PASS is adjudicated by the chosen loop, never by a prose claim.

Its defining constraint: acceptance depth follows the claim. Informal work makes no formal PASS claim; formal verification keeps the deterministic verifier, report, renders, rebuild proof, and method evidence.

## When to reach for it

You invoke this by typing `/build-verify`, and the agent won't reach for it on its own. Reach for it when building a slice after a design brief, formal engineering sheet, or task statement.

## Prerequisites

- Informal: none beyond the existing source, toolchain, and commands. A design brief is optional; the task's declared acceptance is enough.
- Formal: a signed or trial-authorized [engineering sheet](./engineering-sheet.md), modeling config with formal fields, reference locations, and a verifier command. Missing pieces route the user to `/engineering-sheet` or `/setup-modeling-skills`.

## The loop

A slice is one feature, part, interface, or explainable result taken to acceptance, not all sketches first. Informal loops name the command, render, script, or review that shows failure, fix the failing geometry, parameters, or explanation, and record the evidence; explanation or teaching slices need no kernel source. Formal loops read the report's check id, expected vs actual, and location; lowering a sheet threshold is a revision, not a fix; on PASS the truth artifact must rebuild from the documented command and the renders plus report must exist at their configured paths. Manual or unsupported checks are recorded honestly, not counted as kernel passes. A stubborn failure follows the [diagnosing-model](./diagnosing-model.md) gate: no hypothesis until a command already goes red on the symptom.

## It's working if

- Informal: the declared acceptance is observed and its evidence is recorded; no formal PASS is claimed.
- Formal: the report says `pass`, renders exist, the artifact rebuilds from a clean run, and fixture runs use override flags without overwriting green evidence.
- Failed attempts name the check id or observed mismatch and location rather than describing the model vaguely.

## Where it fits

`build-verify` is the execution chain step after [engineering-sheet](./engineering-sheet.md). It drives [model-verification](./model-verification.md)'s formal contract and hands evidence to review and delivery. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
