---
name: ask-3d
description: "Ask which modeling skill or flow fits your situation. A router over the modeling skills in this repo."
disable-model-invocation: true
---

# Ask 3D

You don't remember every modeling skill, so ask.

Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

The modeling skills cover the **modeling way** for general 3D modeling: parts, assemblies, fabrication, scenes, and web/visual assets. Kernel commands (the tool) belong to the kernel's own skill; the modeling skills own the way.

A **flow** is a path through the skills. Most paths run along one **main flow**, and on-ramps merge onto it. Everything else is standalone, or a vocabulary layer that runs underneath.

## The main flow: idea → verified artifact

1. **`/setup-modeling-skills`** runs once per repo: truth artifact, artifact profile, kernel skill, reference directory, units/tolerances, and a verifier proven red-capable. Missing config blocks the rest.
2. **Gather the raw material.**
   - Messy references (drawings, datasheets, standards, measurements, images, conflicting revisions) → **`/ref-intake`** turns them into an indexed evidence register with source authority, units/frames, extraction records, and conflicts.
   - Existing, legacy, or as-built geometry → **`/model-intake`** records a measured baseline, separates as-built from target, and chooses frozen-model edit versus parametric rebuild.
   - Open research questions → **`/research`**; design questions that need a runnable answer → **`/prototype`**; human decisions → **`/grill-me`** or **`/grill-with-docs`**.
3. **`/engineering-sheet`** turns the inputs into the commitment point: references, dimensions with provenance, tolerances and tolerance stack, interfaces/motion/BOM, manufacturing constraints, risk/assumptions, verification plan with method classes, out of scope, open questions. A human signs it (or an explicit trial authorization is recorded with pending sign-off). It pulls **`/tolerance-stack`**, **`/manufacturing-checks`**, **`/physics-verification`**, and **`/model-design`** as vocabulary.
4. **Build one slice at a time** with **`/build-verify`**: one vertical slice → deterministic verifier → renders + report → fix → rerun until PASS. **`/model-verification`** holds the report/check/kernel-adapter rules. When a build fails hard, **`/diagnosing-model`** refuses hypotheses until a tight red-capable loop exists.
5. **Physical validation when reality must decide** → **`/prototype-validation`** plans the sample build and measurements, records `prototype`/`inspection` evidence against the sheet, and raises sheet revisions for mismatches.
6. **`/model-review`** reviews the finished build on two axes in parallel — Standards and Sheet. **`/deliver-model`** packages the truth artifact, renders, report, signed sheet, deviations, read-back, and reproduce command, and gates one-way-door handoffs on human approval.

Keep grilling, reference intake, model intake, and the engineering sheet in one thread; each build slice can run in fresh context from the sheet.

## On-ramps

- **References are messy, incomplete, or conflicting** → **`/ref-intake`**. Then go to `/engineering-sheet` with an evidence register, not a folder dump.
- **Existing, legacy, scanned, or as-built model to modify** → **`/model-intake`**. It produces a baseline and a strategy, then merges at `/ref-intake` or `/engineering-sheet`.
- **A model fails to build, fails a check, prints wrong, or won't read back** → **`/diagnosing-model`**. Once fixed, confirm green with `/build-verify`.
- **A huge foggy effort too big for one session** → **`/wayfinder`** charts decision tickets first, producing decisions rather than geometry; merge onto the main flow at `/ref-intake` or `/engineering-sheet`.
- **Periodic upkeep or before a big change** → **`/improve-model-architecture`** surveys deepening opportunities (governing parameters, datums, seams, checks) and returns decisions to `/engineering-sheet` or `/build-verify`.

## Vocabulary underneath

Model-invoked references that run beneath the other skills. Reach for them directly when the words, not the process, are the problem, or let the skills above pull them in.

- **`/model-verification`**: authority separation, the tight verifier loop, report schema, checks catalog, kernel adapter contract, artifact profiles.
- **`/model-design`**: design intent vocabulary — governing parameters, datums, interface seams, rebuild robustness, configurations.
- **`/tolerance-stack`**: critical characteristics, tolerance stack-ups (worst-case/RSS), fits, thermal/measurement uncertainty, inspectability.
- **`/manufacturing-checks`**: process profiles and DFM/DFA checks, drawing/export/BOM requirements, one-way-door approvals.
- **`/physics-verification`**: authority by claim type, analytic/simulation/prototype/inspection evidence, assumptions and cross-checks.
- **`/domain-modeling`**: sharpen the project's domain language and record hard-to-reverse decisions as ADRs.

## Standalone and periodic

- **`/improve-model-architecture`**: surveys deepening opportunities in a model; outputs candidates and a decision, not geometry changes.
- **`/prototype-validation`**: physical validation plan and evidence loop for fit/function/manufacturability claims that kernel or simulation cannot settle.

## Standalone and reused

- **`/research`** gathers primary-source answers into a cited file; **`/prototype`** answers one design question with throwaway work kept as a primary source; **`/grill-with-docs`** / **`/grill-me`** / **`/grilling`** drive decisions; **`/triage`** handles incoming reports; **`/wayfinder`** handles huge foggy efforts; **`/retro`** turns failures into environment checks; **`/handoff`** carries state across sessions/agents; **`/teach`** explains a concept in a durable lesson; **`/to-questionnaire`** turns a plan into a questionnaire for someone with context; **`/wait-what`** levels with you when a reply went over your head; **`/wizard`** builds a bash wizard for steps only a human can perform; **`/writing-for-agents`** is the standard for writing any skill or agent doc.

## Precondition

**`/setup-modeling-skills`** configures the modeling workspace, including its issue tracker, triage labels, domain docs, and modeling config. If those config docs are missing, skills fall back to local markdown under `.scratch/<feature-slug>/`.

## Rules

- One skill at a time unless a flow explicitly chains them.
- Read the skill before quoting it or skipping a step.
- State the leading word of the situation ("this is a Sheet failure, not a Standards failure") and point to the next skill.
