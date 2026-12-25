# 3dskills

The shared language of the modeling way: agent skills for serious 3D modeling.

## Language

**Modeling way** (建模之道):
The suite's discipline: a modeling step counts only when a deterministic verifier passes and concrete evidence exists. The modeling skills in `skills/modeling/` implement it; the general productivity skills in `skills/productivity/` support the flows around it. _Avoid_: 3D workflow, modeling pipeline.

**Truth artifact**:
The persistent output a modeling step leaves behind: STEP, STL, 3MF, `.blend`, a web scene, or an engineering drawing. Tool selection starts from the truth artifact. _Avoid_: deliverable, export, result file.

**Authority separation**:
Validation authority never belongs to the executor. Each claim type has its own authority: a deterministic geometry kernel for geometry; analytic calculation, validated simulation, or physical test for physical claims; inspection for produced parts; a qualified human for safety and trade-offs. _Avoid_: self-check, agent validation.

**Kernel skill**:
The tool's own skill for a modeling engine, owning concrete commands and output quirks. The modeling skills own the way and stay kernel-agnostic. _Avoid_: adapter that mixes engine CLI into a modeling skill.

**Artifact profile**:
The kind of 3D output a workspace produces (mechanical part/assembly, additive print, sheet metal, injection-molded, DCC scene, web asset) and the checks/deliverables it makes mandatory. Recorded in `docs/agents/modeling.md`. _Avoid_: "file type", deliverable.

**Critical characteristic (CTQ)**:
A dimension, fit, or interface whose variation breaks function, safety, fit, or assembly; it has a datum frame, tolerance stack-up, margin, and inspectability plan. _Avoid_: important dimension.

**Evidence register**:
The indexed record of `ref/` primary sources with source, version/date, authority, constraints, and extraction locations; conflicts and gaps become open questions. _Avoid_: reference folder, attachments.

**Verification kernel**:
The deterministic code that adjudicates the model: geometry kernel checks, manufacturing DRC, thickness/collision/overhang analysis, or a render + report harness. _Avoid_: checker script, linter.

**Dual-track evidence**:
The mandatory evidence pair: multi-angle renders (visual) and a machine-readable report (numeric). Both are required before claiming done. _Avoid_: screenshot, summary.

**Closed loop**:
The fixed cycle code -> build -> render/report -> review -> adjust, run until the verifier passes. _Avoid_: build step, iterative fix.

**Dimension provenance**:
The recorded origin of each number: `measured` (measurement file), `user` (requirement or decision), `standard` (standard or datasheet), `derived` (formula + input dimension ids), or `assumed` (open question). Untraceable numbers are recorded as open questions, not spec. _Avoid_: source, assumption log.

**Engineering sheet**:
The committed design document carrying dimensions, tolerances, provenance, and the verification plan. The non-delegable commitment point between design divergence and build. _Avoid_: build plan, specification.

**Dossier**:
Primary-source research collected before design divergence. _Avoid_: notes, background.

**Reference input**:
A file under the workspace's `ref/` directory (default `ref/`, configured in `docs/agents/modeling.md`): a spec, drawing, datasheet, standard, measurement, or reference image the model is built against. Immutable primary source; cited by path. _Avoid_: attachment, source file, input data.

## Relationships

- A **truth artifact** is judged by a **verification kernel** under **authority separation**
- A **closed loop** ends only when **dual-track evidence** passes
- An **engineering sheet** records **dimension provenance** and the verification plan
- A **dossier** feeds design divergence, which produces the **engineering sheet**
- An **engineering sheet** cites **reference inputs** by path; an `assumed` provenance value becomes an open question
- The **evidence register** indexes **reference inputs** and their authority; conflicting values become open questions
- Each **artifact profile** selects the mandatory checks and deliverable read-back for its **truth artifact**
- Every **critical characteristic** has a tolerance stack-up, margin, and inspection plan

## Flagged ambiguities

- "verification" was used for both the verifier code and its report. Resolved: the code is the **verification kernel**; its outputs are **dual-track evidence**.
- "spec" was used for both the engineering sheet and a ticket spec. Resolved: the modeling artifact is the **engineering sheet**; a planning artifact stays a ticket or spec.
