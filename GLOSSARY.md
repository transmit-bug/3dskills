# 3dskills

The shared language of the modeling way: agent skills for serious 3D modeling.

## Language

**Modeling way** (建模之道):
The suite's discipline: a modeling claim is judged by the authority that can settle it and carries evidence proportional to the claim. Informal work can finish at visual, script, human, or explanation acceptance; formal release claims add a deterministic verifier, dual-track evidence, and sign-off. The modeling skills in `skills/modeling/` implement it; the general productivity skills in `skills/productivity/` support the flows around it. _Avoid_: 3D workflow, modeling pipeline.

**Truth artifact**:
The persistent output a modeling step leaves behind: STEP, STL, 3MF, `.blend`, a web scene, or an engineering drawing. Tool selection starts from the truth artifact. _Avoid_: deliverable, export, result file.

**Authority separation**:
Validation authority never belongs to the executor. Each claim type has its own authority: a deterministic geometry kernel for geometry; analytic calculation, validated simulation, or physical test for physical claims; inspection for produced parts; a human for visual and aesthetic judgement; a qualified human for safety and trade-offs. _Avoid_: self-check, agent validation.

**Kernel skill**:
The tool's own skill for a modeling engine, owning concrete commands and output quirks. The modeling skills own the way and stay kernel-agnostic. _Avoid_: adapter that mixes engine CLI into a modeling skill.

**Artifact profile**:
The kind of 3D output a formal verification or release claim covers (mechanical part/assembly, additive print, sheet metal, injection-molded, DCC scene, web asset) and the checks/deliverables it makes mandatory. Recorded in `docs/agents/modeling.md` when formal verification is set up. Informal work does not need a profile. _Avoid_: "file type", deliverable.

**Critical characteristic (CTQ)**:
A dimension, fit, or interface whose variation breaks function, safety, fit, or assembly; when applicable it has a datum frame, tolerance stack-up, margin, and inspectability plan. _Avoid_: important dimension.

**Evidence register**:
The indexed record of reference sources with source, version/date, authority, constraints, and extraction locations; sources are indexed in place and copied only when needed. Conflicts and gaps become open questions. _Avoid_: reference folder, attachments.

**Verification kernel**:
The deterministic code that adjudicates a formal claim: geometry kernel checks, manufacturing DRC, thickness/collision/overhang analysis, or a render + report harness. _Avoid_: checker script, linter.

**Dual-track evidence**:
The formal release evidence pair: profile-required renders (visual) and a machine-readable report (numeric). Both are required before a formal PASS; informal work uses whatever evidence its declared acceptance requires. _Avoid_: screenshot, summary.

**Closed loop**:
The cycle build -> feedback -> adjust until the claim's evidence passes. The formal loop uses a deterministic verifier, report, and renders; an informal loop may use an existing command, render diff, human review, or explanation check. _Avoid_: build step, iterative fix.

**Dimension provenance**:
The recorded origin of each number: `measured` (measurement file), `user` (requirement or decision), `standard` (standard or datasheet), `derived` (formula + input dimension ids), or `assumed` (open question). Untraceable numbers are recorded as open questions, not spec. _Avoid_: source, assumption log.

**Engineering sheet**:
The formal commitment document carrying dimensions, tolerances, provenance, and the verification plan; a human signs it or records a trial authorization. The non-delegable commitment point between design divergence and formal build. _Avoid_: build plan, specification.

**Design brief**:
The short, non-blocking commitment record for informal work: intent, sources, key parameters, open questions, and declared acceptance. It is not signed and does not block a build. _Avoid_: spec, ticket.

**Dossier**:
Primary-source research collected before design divergence. _Avoid_: notes, background.

**Reference input**:
A source the model is built against: a spec, drawing, datasheet, standard, measurement, or reference image. Indexed at its existing location by default and copied only when volatile, external, or requested; an immutable primary source cited by path. _Avoid_: attachment, source file, input data.

## Relationships

- A **truth artifact** is judged by a **verification kernel** under **authority separation**
- A **closed loop** ends when the evidence its claim requires passes; formal claims require **dual-track evidence**
- An **engineering sheet** records **dimension provenance** and the verification plan; a **design brief** records intent for informal work
- A **dossier** feeds design divergence, which produces the **engineering sheet** or **design brief**
- An **engineering sheet** cites **reference inputs** by path; an `assumed` provenance value becomes an open question
- The **evidence register** indexes **reference inputs** and their authority; conflicting values become open questions
- An **artifact profile** selects the mandatory checks and deliverable read-back for formal claims on its **truth artifact**
- When a **critical characteristic** applies, it has a tolerance stack-up, margin, and inspection plan

## Flagged ambiguities

- "verification" was used for both the verifier code and its report. Resolved: the code is the **verification kernel**; its formal outputs are **dual-track evidence**.
- "spec" was used for both the engineering sheet and a ticket spec. Resolved: the modeling artifact is the **engineering sheet** (or **design brief**); a planning artifact stays a ticket or spec.
- "mode" was proposed for repository-level process depth and rejected: depth follows the work's claim, not a stored repository mode.
