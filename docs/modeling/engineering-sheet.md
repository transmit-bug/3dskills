## What it does

`engineering-sheet` turns inputs into the modeling **commitment point** at the depth the work needs. By default it records a short, non-blocking **design brief**: intent, sources, key parameters, open questions, and declared acceptance. When the work needs formal acceptance, it produces the full **engineering sheet** with provenance, tolerances, verification plan, risks, and revision history; a human signs it, or a trial authorization is recorded with pending sign-off.

Its defining constraint: a brief records intent and never blocks work; a formal sheet is the non-delegable commitment point where the agent drafts and challenges and a human signs.

## When to reach for it

You invoke this by typing `/engineering-sheet`, and the agent won't reach for it on its own. Reach for it when a decision or set of parameters is worth recording, or before a formal build. For gathering requirements use [grill-with-docs](../../skills/productivity/grill-with-docs/SKILL.md); for slicing a formal sheet use [to-tickets](../../skills/productivity/to-tickets/SKILL.md).

Missing modeling config, reference directory, glossary, ADR, or tracker files are not blockers; the skill reads what exists and uses the local markdown fallback `.scratch/<feature-slug>/` when a file is needed. A brief may stay in the conversation.

## Brief vs formal sheet

Both forms keep the build's target out of chat history. The design brief ([format](../../skills/modeling/engineering-sheet/DESIGN-BRIEF-FORMAT.md)) is short and non-blocking. The formal engineering sheet ([format and rules](../../skills/modeling/engineering-sheet/ENGINEERING-SHEET-FORMAT.md)) is used when the work claims formal acceptance — manufacturing or production delivery, safety or regulatory approval, signed handoff, a one-way door, or deterministic PASS. It owns provenance, verification-plan coverage, threshold sources, applicability (`N/A — <reason>` for disciplines that do not apply), sign-off/trial state, and revisions. Vocabulary skills such as [tolerance-stack](./tolerance-stack.md), [manufacturing-checks](./manufacturing-checks.md), and [physics-verification](./physics-verification.md) are pulled in only when their conditions hold.

## It's working if

- Informal: the brief names intent, acceptance, key parameters, open questions, and simplifications; it is not signed and no formal PASS is claimed.
- Formal: the sheet exists at the resolved location and is signed or trial-authorized (pending sign-off recorded for a trial scope); its format's coverage, provenance, and threshold-source rules hold; applicable evidence is present and non-applicable disciplines carry `N/A — <reason>`; post-sign-off changes follow the format's revision rules.
- The build and review read the brief or sheet instead of reconstructing intent from chat.

## Where it fits

`engineering-sheet` sits between requirements gathering and build: [grill-with-docs](../../skills/productivity/grill-with-docs/SKILL.md) -> brief or engineering sheet -> [build-verify](./build-verify.md). Its formal verification plan follows [model-verification](./model-verification.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
