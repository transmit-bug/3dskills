## What it does

`deliver-model` is the delivery gate. It turns a verified build into a handoff package: truth artifacts, renders, `report.json`, the signed engineering sheet, deviations/open questions, read-back evidence, hashes, and reproduce command, plus a delivery note. It refuses incomplete evidence and gates **one-way doors** on named human approval.

Its defining constraint: the agent packages and reads back; it never self-approves an irreversible step or signs a safety/compliance release.

## When to reach for it

You invoke this by typing `/deliver-model`, and the agent won't reach for it on its own. Reach for it after [build-verify](./build-verify.md) has reached PASS and [model-review](./model-review.md) has run (or was explicitly skipped).

## Prerequisites

- Signed [engineering sheet](./engineering-sheet.md) or explicit trial authorization with pending human confirmation.
- Passing report with renders and artifacts; modeling config and `ref/` present.

## The read-back gate

Delivery requires reopening every exported deliverable with an independent read-back: units, scale, orientation, coordinate frame, part names, and solid/mesh validity. A structural/metadata-only read-back is recorded as a limitation, not as proof that exported geometry survived. Rebuilding from the recorded command and comparing hashes/measurements proves reproducibility.

## Risk and door

The delivery note carries a one-way or two-way door call and blast radius. One-way doors (tooling, purchase, production release, certifications) require explicit named human approval recorded in the package; missing approval ships the package as pending approval, never as released.

## It's working if

- The package contains every deliverable required by the artifact profile and process.
- Read-back results (geometric or structural-only) and limitations are recorded.
- Deviations, waivers, open questions, hashes, tool versions, and the reproduce command appear in the delivery note.
- One-way-door/safety approvals are named humans or marked pending.

## Where it fits

`deliver-model` is the last chain step after [model-review](./model-review.md). It consumes the [engineering sheet](./engineering-sheet.md), [model-verification](./model-verification.md) report contract, and [manufacturing-checks](./manufacturing-checks.md) deliverable contract.
