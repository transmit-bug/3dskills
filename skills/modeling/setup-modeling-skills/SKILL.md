---
name: setup-modeling-skills
description: "Record this repo's modeling context: existing sources and commands, references, optional formal verification fields, and project config docs."
disable-model-invocation: true
---

# Setup Modeling Skills

Record the per-repo context that helps modeling skills work well. Setup is optional: a repo can model without it, and informal work needs only the existing source and commands.

- **Existing context**: model source(s) and outputs, build/check/regenerate commands, existing verification, reference locations, units, kernel tools.
- **Formal verification fields** (only when the work needs formal acceptance): truth artifact, artifact profile, deterministic verifier, report/renders paths, tolerances, deliverable contract, process/material.
- **Project config docs** (optional): issue tracker, triage labels, and domain docs under `docs/agents/`.

This is a prompt-driven skill, not a deterministic script.

## Confirmation gate

Survey the repo, present what you found and what you propose to write, and wait for explicit user confirmation before writing anything. If no interactive user is available or the user has not answered, stop at the presentation and write nothing. Proceed without confirmation only when the user explicitly authorized defaults or automation; record that authorization and the defaults applied in the config and in your message.

## Process

### 1. Survey

Read what exists; don't assume:

- Model sources and outputs: parametric scripts, CAD files, renders, drawings, `output/` directories, existing build/regenerate scripts, BOMs, export settings.
- Consumer intent: teaching, concept, scene/visual asset, mechanical delivery, or other; whether the work needs formal acceptance; artifact profile when formal (read [PROFILES.md](../model-verification/PROFILES.md)).
- Kernel skills and tools on the machine: an installed kernel skill, a kernel CLI on PATH, project converters. The kernel's own skill owns concrete commands; look for it instead of embedding commands here.
- References: existing homes such as `knowledge/`, `docs/`, `ref/`, README, URLs; do not assume a `ref/` directory must exist.
- Existing verification: `verify.sh`, `regen.sh`, test/check scripts, git hooks, CI.
- Project config docs: `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`; git remote and `gh`/`glab` availability.

### 2. Record the shared context

After confirmation, write `docs/agents/modeling.md` using the seed in [modeling.md](./modeling.md). Record only what exists or the user chose:

- Existing model source(s), build/regenerate command, existing check/verify command, reference locations and how they are indexed, units, and any kernel/tool version.
- In informal work, leave formal-only fields out or mark them `not-applicable`; do not invent tolerances, processes, deliverables, or a verifier.
- If references live in `knowledge/`, `docs/`, or another repo home, index them there; create a reference directory only when the repo lacks one and the user wants one.

### 3. Formal verification fields (only when needed)

When the user wants formal acceptance, manufacturing delivery, safety/regulatory work, or deterministic PASS evidence:

- Choose the truth artifact and kernel skill that produce it; choose the artifact profile from [PROFILES.md](../model-verification/PROFILES.md) and record it. If no kernel skill exists, ask the user to install or name one.
- Record the units, tolerance policy, process/material context, deliverable contract, report/renders paths, and reference locations in `docs/agents/modeling.md`.
- Reuse an existing verify command if it can adjudicate the profile checks, emit a report and renders, exit nonzero on failure, and accept overrides (or documented equivalents). Otherwise call the Skill tool with `model-verification` and build the project verifier following its report/check/profile/adapter rules. The kernel's own exit code is not the verdict.
- Prove the loop is live: run the verifier on the existing source or a small placeholder, confirm the report parses and renders exist, break one check on a scratch copy using the override arguments so green output is untouched, confirm red, restore, and confirm the default run stays PASS. Provisional checks from setup use `provisional: setup`; the engineering sheet later aligns ids and thresholds.
- Never create a second verifier when an existing one covers the job.

### 4. Project config docs (optional)

After confirmation, write missing docs only when the repo's workflow needs tracked work or the user asks:

- Issue tracker → `docs/agents/issue-tracker.md` from [templates/issue-tracker-local.md](./templates/issue-tracker-local.md) (default when there is no remote), [templates/issue-tracker-github.md](./templates/issue-tracker-github.md), or [templates/issue-tracker-gitlab.md](./templates/issue-tracker-gitlab.md) (only with a reachable remote).
- Triage labels → `docs/agents/triage-labels.md` from [templates/triage-labels.md](./templates/triage-labels.md).
- Domain docs → `docs/agents/domain.md` from [templates/domain.md](./templates/domain.md). Leave `GLOSSARY.md` and ADRs to be created lazily by `domain-modeling`.
- Keep existing files and user edits. If the user wants no tracker files, skip them; local markdown under `.scratch/<feature-slug>/` remains the fallback.
- If `AGENTS.md` or `CLAUDE.md` exists (edit the existing one; do not create both), point its `## Agent skills` block at the docs that exist.

## Done when

- **Unconfirmed stop:** findings presented, nothing written, and a confirmation request pending. This is a complete run; do not keep pushing toward writes.
- When the user confirmed the writes (or explicitly authorized defaults/automation, recorded), `docs/agents/modeling.md` records the shared context: existing sources, build/check commands, reference locations, and units; formal fields are filled only when formal verification is needed.
- If formal verification was requested, a reused or created verifier has produced a report and renders, went red on a seeded defect without overwriting green evidence, and passes on the default source; its profile and limitations are recorded.
- Project config docs were written only when the workflow needed them; reference files were not copied or reorganized without a reason.
- The user is told what was written and the next skill for their situation (`/engineering-sheet` for a brief or formal sheet, `/build-verify` to start building, or `/ask-3d`).
