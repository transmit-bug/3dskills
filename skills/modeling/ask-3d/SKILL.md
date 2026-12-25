---
name: ask-3d
description: "Ask which modeling skill or flow fits your situation. A router over the modeling skills in this repo."
disable-model-invocation: true
---

# Ask 3D

You don't remember every modeling skill, so ask.

Before stating what a skill does or recommending a step be skipped, read that skill's SKILL.md: the summaries here are for orientation only.

The modeling skills cover the **modeling way** for general 3D modeling: parts, assemblies, fabrication, scenes, and web/visual assets. Kernel commands belong to the kernel's own skill; the modeling skills own the way.

The skills follow one recommended **main flow** and a set of composable **on-ramps** and **vocabulary**. Depth follows the work's claim: concept, teaching, and informal work finish at visual, script, human, or explanation acceptance; formal release work goes deeper with a signed or trial-authorized engineering sheet, deterministic verifier, report, review, and read-back. There is no repository mode to choose.

This router only points. User-invoked skills are entered by the user typing `/name`; name the next skill for the user to run and do not fire another user-invoked skill from here.

## The main flow: idea → artifact

1. **Start from what exists.** Use the existing model source, build/render commands, and kernel skill. When references are messy or scattered, `/ref-intake` indexes them in place; when starting from legacy or as-built geometry, `/model-intake` records an inventory or measured baseline. Research, prototype, and grilling skills settle open questions. No setup is required before modeling.
2. **Commit the target with `/engineering-sheet`.** By default it records a short, non-blocking **design brief**: intent, sources, key parameters, open questions, and the declared acceptance. When the work needs formal acceptance (manufacturing, production, safety or regulatory, signed handoff, or a deterministic PASS claim), the same skill produces the full engineering sheet. A human signs it, or an explicit trial authorization is recorded with pending sign-off. Pull `/tolerance-stack`, `/manufacturing-checks`, `/physics-verification`, and `/model-design` only where their conditions hold; otherwise omit them or record `N/A — <reason>`.
3. **Build and verify with `/build-verify`.** For informal work, iterate with the project's existing commands, renders, scripts, or human acceptance, without claiming formal PASS. When formal verification is claimed, take one vertical slice at a time through the deterministic verifier loop: report plus renders, fix, rerun until PASS. `model-verification` holds the formal report/check/kernel-adapter rules; when a build fails hard, `diagnosing-model` refuses hypotheses until a tight red-capable loop exists.
4. **Physical validation when reality must decide.** When a physical question cannot be settled by kernel or simulation, `/prototype-validation` plans and records the sample and measurements; in informal work it plans against the brief or task acceptance.
5. **Review and hand off.** `/model-review` gives an independent two-axis review when a signed or trial-authorized sheet and modeling config exist; for informal work it degrades to a lightweight read-only review. `/deliver-model` packages the artifact, use notes, and limitations for an informal handoff, or the full formal release package with evidence, read-back, deviations, hashes, reproduce command, and named approvals when formal delivery is claimed.

Keep grilling, reference intake, model intake, and the brief or sheet in one thread; build slices can run in fresh context from the brief or sheet.

## On-ramps

- **References are messy, incomplete, or conflicting** → **`/ref-intake`**. Index existing sources in place; copy only when needed. The next step is `/engineering-sheet` or `/build-verify`.
- **Existing, legacy, scanned, or as-built model to modify** → **`/model-intake`**. A short inventory is enough for informal work; a measured baseline and rebuild strategy are for changes or formal sheets. The next step is `/engineering-sheet` or `/build-verify`.
- **A model fails to build, fails a check, prints wrong, or won't read back** → **`/diagnosing-model`**. Builds a red-capable loop from the existing command, render diff, script, or probe before hypothesising; once fixed, `/build-verify` confirms acceptance.
- **A huge foggy effort too big for one session** → **`/wayfinder`** charts decision tickets first, producing decisions rather than geometry; the next step is `/ref-intake` or `/engineering-sheet`.
- **Periodic upkeep or before a big change** → **`/improve-model-architecture`** surveys deepening opportunities and returns decisions to `/engineering-sheet` or `/build-verify`.
- **Repo context needs recording** → **`/setup-modeling-skills`** records existing sources, commands, and reference locations, and sets up formal verification fields only when needed. It is optional and writes only after explicit confirmation.

## Vocabulary underneath

Model-invoked references that run beneath the other skills. Reach for them directly when the words, not the process, are the problem, or let the skills above pull them in when their condition holds.

- **`model-verification`**: formal verification discipline — authority separation, tight verifier loop, report schema, checks catalog, kernel adapter contract, artifact profiles.
- **`model-design`**: design intent vocabulary — governing parameters, datums, interface seams, rebuild robustness, configurations.
- **`tolerance-stack`**: critical characteristics, tolerance stack-ups (worst-case/RSS), fits, thermal/measurement uncertainty, inspectability.
- **`manufacturing-checks`**: process profiles and DFM/DFA checks, drawing/export/BOM requirements, one-way-door approvals.
- **`physics-verification`**: authority by claim type, analytic/simulation/prototype/inspection evidence, assumptions and cross-checks.
- **`model-review`**: two-axis Standards and Sheet review.
- **`domain-modeling`**: sharpen the project's domain language and record hard-to-reverse decisions as ADRs.

## Standalone and periodic

- **`/improve-model-architecture`**: surveys deepening opportunities in a model; outputs candidates and a decision, not geometry changes.
- **`/prototype-validation`**: physical validation plan and evidence loop for fit/function/manufacturability claims that kernel or simulation cannot settle.

## Standalone and reused

- **`/research`** gathers primary-source answers into a cited file; **`/prototype`** answers one design question with throwaway work kept as a primary source; **`/grill-with-docs`** / **`/grill-me`** / **`/grilling`** drive decisions; **`/triage`** handles incoming reports; **`/wayfinder`** handles huge foggy efforts; **`/retro`** turns failures into environment checks; **`/handoff`** carries state across sessions/agents; **`/teach`** explains a concept in a durable lesson; **`/to-questionnaire`** turns a plan into a questionnaire for someone with context; **`/wait-what`** levels with you when a reply went over your head; **`/wizard`** builds a bash wizard for steps only a human can perform; **`/writing-for-agents`** is the standard for writing any skill; **`/to-tickets`** slices an accepted sheet or brief into build tickets.

## Precondition

There is no universal precondition. `docs/agents/modeling.md` and reference locations are recorded by `/setup-modeling-skills` when the repo needs them; missing config docs fall back to local markdown under `.scratch/<feature-slug>/`. Formal verification needs a verifier and reference locations, but informal modeling can start from existing files and commands.

## Done when

The user has the next skill or flow step for their situation, with its invocation name and the leading word of the situation, and no other skill was fired from this router.

## Rules

- One skill at a time unless a flow explicitly chains them.
- Read the skill before quoting it or skipping a step.
- State the leading word of the situation ("this is a Sheet failure, not a Standards failure") and name the next skill for the user to run.
- User-invoked skills are entered by the user typing `/name`; this router only points.
- Do not claim formal PASS or formal release evidence for work that has not produced it.
