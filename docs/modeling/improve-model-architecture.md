## What it does

`improve-model-architecture` surveys a modeling workspace for **deepening opportunities**: places where pulling a value, datum, interface seam, configuration, or verifier check behind one deep concept concentrates change and verification. It writes up candidates with before/after sketches and a strength badge, then grills the one you pick. It never changes geometry itself.

Its defining constraint: the **concentration test** — would the restructuring concentrate change and verification behind a smaller interface, or just move complexity into callers/parts? Only the first kind becomes a candidate.

## When to reach for it

You invoke this by typing `/improve-model-architecture`, and the agent won't reach for it on its own. Reach for it periodically, before a big change ("how can we make this change easy?"), or when a legacy/shallow model resists edits. It can survey existing files without a signed engineering sheet and labels candidates exploratory when no sheet exists.

| Situation | Where to go |
| --- | --- |
| You already picked a module/feature and need to design it | [model-design](./model-design.md) |
| Something is broken right now | [diagnosing-model](./diagnosing-model.md) |
| A huge effort too big for one session | `wayfinder` |
| A standards/requirements review of a build | [model-review](./model-review.md) |

## How it works

It scopes by the user's direction or recent change hot spots, reads the modeling config, engineering sheet or design brief, report/review/diagnosis records, `GLOSSARY.md`, and ADRs when they exist, then surveys friction: duplicated/hardcoded governing parameters, leaking datums/seams, fragile rebuild paths, copied configurations, hard-to-verify CTQs, scattered simplifications. If the host has no sub-agent tool, it runs a separate read-only pass and says so. Candidates carry parts involved, problem, solution, benefits (leverage/locality/verification), before/after sketch, strength (`Strong` / `Worth exploring` / `Speculative`), and ADR conflicts. Topic pick -> grilling with `model-design` vocabulary -> decision recorded in GLOSSARY/ADR or brief/sheet update; the next step for the user is [engineering-sheet](./engineering-sheet.md) or [build-verify](./build-verify.md).

## It's working if

- Every candidate passes the concentration test and cites concrete parts/features.
- The survey changes no geometry or thresholds; the picked candidate produces a recorded decision and the next user-run step is named.
- ADR conflicts are flagged only when real; benefits are stated in leverage/locality/verification terms.

## Where it fits

`improve-model-architecture` is periodic upkeep beside the main flow; it consumes [model-review](./model-review.md)/[diagnosing-model](./diagnosing-model.md) findings and feeds decisions into [engineering-sheet](./engineering-sheet.md). Its vocabulary comes from [model-design](./model-design.md).
