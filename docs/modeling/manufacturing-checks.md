## What it does

`manufacturing-checks` is the manufacturing and documentation discipline: process profiles (subtractive, additive, injection, sheet metal, casting/forging/welding, surface finishing), mandatory DFM/DFA checks when a process applies, the **deliverable contract** (drawing, BOM, export settings, read-back), and **one-way-door** approvals.

Its defining constraint: the process profile and artifact profile select which checks are mandatory; unsupported or unmeasured DFM checks are recorded as manual or open questions, never as kernel passes. Work with no manufacturing process records `N/A — no manufacturing process/context` and does not invent a check list.

## When to reach for it

Type `/manufacturing-checks`, or the agent reaches for it automatically when choosing a process, checking manufacturability, or preparing production deliverables. Concept work, teaching examples, pure render/DCC scenes, and web assets with no process do not invoke it. For an individual part's formal verification, use [build-verify](./build-verify.md); for final packaging, use [deliver-model](./deliver-model.md).

## Process profiles

Each process profile groups the checks that matter for that family: tool radius/reach and stock for machining; wall, overhang, support/orientation, shrinkage, and envelope for additive; draft, wall, gates/ejectors, and shrinkage for molding; thickness, bend radius/K-factor, relief, and flat pattern for sheet metal; coating/plating thickness, heat distortion, and clearance impact for finishes. Limits missing from the references are open questions, never guessed. The [skill](../../skills/modeling/manufacturing-checks/SKILL.md) owns the per-process checks and deliverable contract fields.

## Deliverable contract and doors

Every formal deliverable names its drawing/annotation/GD&T, BOM, export format/units/frame/naming/settings, and read-back requirement (geometric or structural-only). One-way doors (tooling, purchase, production release) and safety/regulatory compliance require named human approval; the agent never certifies compliance.

## It's working if

- When it applies, the process/profile is recorded (modeling config or formal sheet; brief or task note for informal work), mandatory checks are in the sheet verification plan for formal work or the brief/task note for informal work, and any formal deliverable contract and read-back are specified and executed.
- One-way doors have named human approval.
- When it does not apply, `N/A — <reason>` is recorded and no DFM check is invented.

## Where it fits

`manufacturing-checks` is the vocabulary layer under [engineering-sheet](./engineering-sheet.md), [build-verify](./build-verify.md), and [deliver-model](./deliver-model.md) when a process is chosen. Artifact profiles live in [model-verification](./model-verification.md); tolerance capability comes from [tolerance-stack](./tolerance-stack.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
