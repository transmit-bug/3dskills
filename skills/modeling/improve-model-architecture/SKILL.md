---
name: improve-model-architecture
description: "Scan a modeling workspace for deepening opportunities and grill the chosen change. Does not change geometry."
disable-model-invocation: true
---

# Improve Model Architecture

Survey a model (or a workspace) for **deepening opportunities**: restructurings that turn a shallow model — hardcoded, duplicated, fragile, unverifiable — into a deep one. The aim is leverage for every change, locality for maintainers, and repeatable verification.

This skill is informed by the project's domain language and built on the shared design vocabulary:

- Call the Skill tool with `model-design` for the vocabulary (**design intent**, **governing parameter**, **datum**, **skeleton**, **interface seam**, **rebuild path**, **rebuild robustness**, **configuration**, **parameter sweep**, **deliberate simplification**, **deep model** / **shallow model**) and its principles. Prefer these terms; the project's established domain vocabulary wins when it is clearer. If no Skill or sub-agent tool is available in this host, read the SKILL.md directly ([model-design](../model-design/SKILL.md)) and run the exploration inline; say so in the report.
- `GLOSSARY.md` names the domain concepts; ADRs in `docs/adr/` record decisions this survey should not re-litigate. If either is absent, follow `docs/agents/domain.md` (or proceed silently when it is absent too) and note it in the report.

## Process

### 1. Explore

**Scope before you scan.** Deepening pays off where future changes land. Decide *where* to look first:

- If the user named a direction (a part, assembly, interface, pain point, upcoming change), take it.
- Otherwise, if version control is present, walk back recent revisions (`git log --oneline`) for hot spots; otherwise use recent sheet revisions, review findings, failure fixtures, and frequently touched parts/references.

Read `GLOSSARY.md`, ADRs, `docs/agents/modeling.md`, the engineering sheet or design brief, latest report, and review/diagnosis records for the area when they exist. If no signed or trial-authorized sheet exists, survey the existing files and label candidates as exploratory; do not block on a missing sheet or config.

Then survey the model source, rebuild path, and verification setup, noting friction. Spawn a sub-agent with a fresh context when the host supports it; otherwise do a separate read-only pass and state that sub-agents were unavailable:

- Where does understanding one requirement or interface require bouncing between many features, parts, files, or scripts?
- Where are **governing parameters** duplicated or hardcoded so one change touches many features/copies?
- Where do **datums** or **interface seams** leak across parts or coordinate frames?
- Where are rebuilds fragile (topology/constraint/boolean sensitivity) so a parameter change breaks the rebuild path?
- Where are configurations copied instead of parameterized?
- Which critical requirements are hard to verify through the current checks, or produce untraceable/manual claims?
- Which **deliberate simplifications** are undocumented or scattered?

Apply the **concentration test** to a suspect change: would pulling the value/contract/check behind one governing parameter, datum, seam, or verifier check concentrate change and verification, or just move complexity to the callers? "Concentrates" is the signal.

### 2. Present candidate deepening opportunities

Write a report (in the conversation, or an HTML/Markdown file in a temp/feature directory if visual before/after diagrams help; never leave throwaway artifacts in the deliverables) with one card per candidate:

- **Parts / features involved**
- **Problem**: the friction today, in `model-design` vocabulary
- **Solution**: plain-English change (governing parameter, datum/skeleton, interface seam, configuration table, verifier check)
- **Benefits**: leverage, locality, and how verification/rebuild robustness improves
- **Before / after** sketch (text diagram or image) showing the shallowness and the deepening
- **Recommendation strength**: `Strong`, `Worth exploring`, or `Speculative`

ADRs: surface a conflicting candidate only when the friction is real enough to justify revisiting the ADR; mark the conflict and why. End with a **Top recommendation** and ask: "Which of these would you like to explore?"

Stop after presenting the candidates; wait for the user to pick one before designing interfaces or editing geometry.

### 3. Grilling loop

Once the user picks a candidate, call the Skill tool with `grilling` to walk constraints, dependencies, what sits behind the seam, what verification survives, and the choice between parametric rebuild, frozen edit, or hybrid. When a shared doc should carry the discussion, tell the user to run `/grill-with-docs` (user-invoked). Without a Skill tool, read [grilling](../../productivity/grilling/SKILL.md) and follow its questions inline; when the user invokes `/grill-with-docs`, read [its SKILL.md](../../productivity/grill-with-docs/SKILL.md) and follow those questions.

Side effects happen inline:

- New or sharpened domain term → update `GLOSSARY.md` (create lazily if missing).
- Rejected candidate with a load-bearing reason → offer to record an ADR.
- Explored alternatives → call `model-design` for vocabulary and decision framing.

The output of the session is a **decision**, not a diff. The next step for the user is `/engineering-sheet` (as a revision when a formal sheet exists, or as a brief update) or `/build-verify` through the normal slices; when a formal sheet exists, governed-value changes follow the revision rule in [ENGINEERING-SHEET-FORMAT.md](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md).

## Done when

- The survey report lists candidates with friction, solution, benefits, before/after, strength, ADR conflicts, and a top recommendation; no geometry or checks changed during the survey.
- If the user picks a candidate, it has a grilled decision recorded (GLOSSARY/ADR or brief/sheet update) and the next step (`/engineering-sheet` or `/build-verify`) is named for the user to run.
- If no live user is available to choose, the survey stops after presenting the candidates and top recommendation, states that the choice is pending user input, and records no decision on the user's behalf.
