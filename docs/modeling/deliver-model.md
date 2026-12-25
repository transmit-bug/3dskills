## What it does

`deliver-model` packages a modeling handoff at the depth the work's claim supports. An informal handoff gives artifacts or source files, how to open or use them, and known limitations. A formal release package gives the full evidence set: signed or trial-authorized engineering sheet, passing report and renders, review, read-back, deviations, hashes, reproduce command, and named approvals.

Its defining constraint: the agent never claims more than the evidence proves and never self-approves an irreversible step or signs a safety/compliance release. Missing approvals ship a package marked pending, never as released.

## When to reach for it

You invoke this by typing `/deliver-model`, and the agent won't reach for it on its own. Reach for it when a result leaves your hands: an informal handoff in everyday work, or after [build-verify](./build-verify.md) PASS and [model-review](./model-review.md) for a formal release.

## Handoff vs formal release

An informal handoff needs only the artifact/source and honest notes; read-back is required only for format-usability claims and records whether it was geometric or structural/metadata-only. A formal release requires the sheet, passing report with renders, review, modeling config, and every deliverable the profile/process requires. Evidence gaps block formal delivery; pending approvals are a distinct pending state. Staged checks whose trigger covers the delivery stage must be run, waived, or excluded.

## Read-back and doors

Visible files are not proof of usable exports: read-back distinguishes geometric verification from structural-only inspection, and structural-only results are recorded as limitations rather than proof that geometry survived. One-way doors (tooling, purchase, production release, certification) and safety/regulatory releases require named human approval; the agent never supplies it.

## It's working if

- Informal: artifact paths, use notes, and limitations are handed off; any claimed format usability has read-back or an explicit unverified limitation; no formal release claim is made.
- Formal: the package contains every required deliverable; read-back and limitations are recorded; deviations, waivers, open questions, hashes, tool versions, sheet revision/hash, and reproduce command are in the delivery note; staged checks triggered by delivery are handled; approvals are named humans or the package is marked pending/blocked.

## Where it fits

`deliver-model` is the handoff step after [build-verify](./build-verify.md) and, for formal release, after [model-review](./model-review.md). It consumes the [engineering sheet](./engineering-sheet.md), [model-verification](./model-verification.md) report contract, and [manufacturing-checks](./manufacturing-checks.md) when they apply.
