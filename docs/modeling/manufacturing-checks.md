## What it does

`manufacturing-checks` is the manufacturing and documentation discipline: process profiles (subtractive, additive, injection, sheet metal, casting/forging/welding, surface finishing), mandatory DFM/DFA checks, the **deliverable contract** (drawing, BOM, export settings, read-back), and **one-way-door** approvals.

Its defining constraint: the process profile and artifact profile select which checks are mandatory; unsupported or unmeasured DFM checks are recorded as manual or open questions, never as kernel passes.

## When to reach for it

Type `/manufacturing-checks`, or the agent reaches for it automatically when choosing a process, checking manufacturability, or preparing production deliverables. For an individual part's kernel verification, use [build-verify](./build-verify.md); for final packaging, use [deliver-model](./deliver-model.md).

## Process profiles

Each profile lists checks such as minimum tool radius/reach/pocket depth and stock envelope for machining; wall, overhang, support/orientation, shrinkage, clearance, drain, and envelope for additive; draft, uniform wall, ribs, gates/ejectors, weld lines, and shrinkage for molding; thickness, bend radius/K-factor, relief, hole-to-edge, flat pattern for sheet metal; coating/plating thickness, heat distortion, and clearance impact for finishes. Limits missing from the references are open questions, never guessed.

## Deliverable contract and doors

Every deliverable names its drawing/annotation/GD&T, BOM, export format/units/frame/naming/settings, and read-back requirement (geometric or structural-only). One-way doors (tooling, purchase, production release) and safety/regulatory compliance require named human approval; the agent never certifies compliance.

## It's working if

- The process/profile is recorded in `docs/agents/modeling.md`.
- Mandatory checks are in the sheet verification plan with threshold source and method, or explicitly excluded with a question.
- The deliverable contract and read-back are specified and executed.
- One-way doors have named human approval.

## Where it fits

`manufacturing-checks` is the vocabulary layer under [engineering-sheet](./engineering-sheet.md), [build-verify](./build-verify.md), and [deliver-model](./deliver-model.md). Artifact profiles live in [model-verification](./model-verification.md); tolerance capability comes from [tolerance-stack](./tolerance-stack.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
