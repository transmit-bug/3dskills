---
name: manufacturing-checks
description: "Manufacturing and documentation discipline for modeling: process profiles (subtractive, additive, molding, sheet metal, surface finishing), DFM/DFA checks, drawing/BOM/export contracts, and one-way-door approvals. Use when choosing a process, checking manufacturability, or preparing production deliverables."
---

# Manufacturing Checks

A model is not serious until the intended process and documentation can make it. This skill supplies the **process profile** checks and **deliverable contract** for general 3D modeling, independent of any specific CAD kernel.

## Applies when

Use when a manufacturing process or material is chosen, a producibility question exists, or production deliverables are needed. Concept, teaching, pure render/DCC, web, and other work with no manufacturing process records `N/A — no manufacturing process/context` where a process section would go; no DFM checks are invented. A formal engineering sheet selects mandatory checks only when a process applies.

## Vocabulary

**Process profile**: the process/material/envelope/capability facts that select mandatory DFM/DFA checks; recorded in the modeling config for formal work, or in the design brief/task note for informal work. _Avoid_: "shop notes".

**DFM/DFA**: design for manufacturing (can it be made at cost/capability) and design for assembly (can it be assembled, accessed, and disassembled). _Avoid_: "inspection" (that is verification of a made part).

**Capability**: the realistic minimum feature, tolerance, wall, overhang, surface, or access the process/material achieves repeatedly. _Avoid_: best-ever sample.

**Deliverable contract**: the exact set of outputs a consumer needs — truth artifact, drawings, BOM, annotations, export settings, units/frame/naming — plus the read-back that proves the exported file is usable.

**One-way door**: an irreversible or expensive step (tooling, purchase, production release, certification) that requires explicit named human approval.

## Process profiles and mandatory checks

Choose the profile(s) from the process/material/envelope facts (in the modeling config for formal work, or the design brief/task note for informal work) and, for formal work, the artifact profile. Put mandatory checks into the formal engineering sheet's verification plan with threshold source and method (`kernel`, `analytic`, `manual`, ...); for informal work, record the checks and their acceptance in the brief or task note.

| Process | Mandatory checks to consider |
| --- | --- |
| Subtractive (CNC/machining) | minimum tool radius and corner reach, deep-pocket/depth-to-diameter, tool access and fixtures, stock envelope, setup/orientation, wall thickness, deburr, thread/insert rules, hole-to-edge |
| Additive (FFF/SLA/SLS/metal) | minimum wall, overhang/bridge angle, supports and build orientation, anisotropy/strength direction, shrinkage/warp allowance, clearance allowance, drain/escape holes, build envelope, tolerance vs print capability |
| Injection molding | draft angles, uniform wall, ribs/radii, gate/ejector locations, weld lines/sink, shrinkage, cycle/cost, tooling is a one-way door |
| Sheet metal | uniform thickness, bend radius, K-factor/bend allowance, relief cuts, hole-to-edge distance, hem, flat pattern, springback, finish |
| Casting / forging / welding | draft/parting line, radii, thickness transitions, heat distortion, weld prep, post-machining allowance |
| Surface / heat treatment | coating/plating/anodizing thickness and masking, heat distortion, post-machining allowance, clearance impact |

Process limits that the references do not state are **open questions**, never guessed numbers. Checks the kernel cannot measure are marked `manual`/`unsupported` per the kernel adapter contract.

## Deliverable contract

For every deliverable required by the artifact profile:

- **Drawing**: views, projection convention, units, dimensions/GD&T, datum scheme, title block, revision, BOM reference.
- **BOM**: part numbers/names, quantities, standard parts and alternates, material/finish, revision.
- **Exports**: format and options (STEP AP/units/frame, 3MF tessellation/units, GLB axis/orientation, mesh tolerances), naming, coordinate frame, metadata retention.
- **Read-back**: reopen each exported file with an independent command and verify units/frame/scale/names/validity; state geometric versus structural-only read-back.
- **Revision bundle**: signed sheet revision, deviations/waivers, report, renders, reproduce command, hashes.

## Rules

- Process profile + artifact profile select mandatory checks; every mandatory check has a threshold, source, and method in the sheet.
- Tradeoffs in cost, lead time, accuracy, and capability are decisions recorded with the sheet; do not optimize silently.
- One-way doors (tooling, purchase, production release) and safety/regulatory compliance require named human approval; the agent never certifies compliance.
- Kernel capabilities decide whether a check is `kernel`, `derived`, `manual`, or `unsupported`; never claim a kernel pass for a manual DFM check.

## Done when

- When no manufacturing process applies, `N/A — <reason>` is recorded and no process profile or DFM check is invented.
- The process profile (and artifact profile in formal work) is recorded where the work keeps its decisions: the modeling config or engineering sheet for formal work, the design brief or task note for informal work.
- In formal work, every mandatory process check appears in the sheet verification plan with threshold source and method, or is explicitly excluded with a question; in informal work, the checks and their acceptance are recorded in the brief or task note.
- A formal deliverable contract is listed with read-back requirements; an informal deliverable names the artifact and limitations.
- Missing process limits and capability numbers are open questions; one-way doors are gated on human approval.

## Reference

- [model-verification/PROFILES.md](../model-verification/PROFILES.md): artifact profiles and their base checks.
- [deliver-model](../deliver-model/SKILL.md): delivery package and read-back gate.
- [engineering-sheet](../engineering-sheet/SKILL.md): where verification rows and approvals are fixed.
