---
name: setup-modeling-skills
description: "Configure this repo for the modeling skills: truth artifact, kernel skill, verifier, references, units, and tolerances."
disable-model-invocation: true
---

# Setup Modeling Skills

Scaffold the per-repo configuration that the modeling skills assume:

- **Truth artifact**: the durable output the build leaves behind (STEP, STL/3MF, `.blend`, web scene, drawing), and the kernel skill that produces and verifies it.
- **Verifier**: the single deterministic command that adjudicates PASS/FAIL and emits the machine-readable report plus renders.
- **Reference inputs**: the `ref/` directory holding the specs, drawings, datasheets, standards, measured data, and reference images the model is built against.
- **Units, tolerances, and manufacturing context**: defaults recorded once for the repo.
- **Project config docs**: issue tracker, triage label vocabulary, and domain docs under `docs/agents/` so every skill knows where issues and domain documents live.

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write. When running without an interactive user (automation, trial), apply the defaults and record them in the config.

## Process

### 1. Explore

Read what exists; don't assume:

- Model sources and outputs: parametric scripts, CAD files, renders, drawings, `output/` directories, existing build/regenerate scripts, BOMs, export settings.
- Consumer intent: artifact profile (read [PROFILES.md](../model-verification/PROFILES.md)), process/material, tolerance standard (ISO/ASME/other), coordinate frame/datum convention, criticality/safety sign-off, and deliverable contract.
- Kernel skills and tools on the machine: an installed kernel skill (for example under `.agents/skills/`), a kernel CLI on PATH, project converters. The kernel's own skill owns concrete commands; look for it instead of embedding commands here.
- `ref/` (or a reference folder under another name), `docs/agents/modeling.md`, `GLOSSARY.md`, `docs/adr/`.
- Existing verification: `verify.sh`, `regen.sh`, test/check scripts, git hooks, CI.
- Project config docs: `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`; git remote, `gh`/`glab` availability, and monorepo signals. Missing config docs are scaffolded in step 5 with local-markdown defaults.

### 2. Choose the truth artifact and kernel

Choose the artifact the downstream consumer needs first; the kernel skill follows it:

| Truth artifact | Kernel shape |
| --- | --- |
| STEP / B-rep | parametric B-rep kernel skill with analytic queries and STEP export |
| STL / 3MF for printing or mesh exchange | mesh kernel skill with watertight, wall-thickness, overhang, and envelope checks |
| `.blend` editable scene | headless DCC kernel skill for geometry checks, renders, and export reads |
| Web scene (GLB / glTF / WebGL) | scene build skill with bounds, collision, and render checks |
| Engineering drawing | drawing export skill with dimension and tolerance checks |

Choose the **artifact profile** from [PROFILES.md](../model-verification/PROFILES.md) that matches the consumer's truth artifact (mechanical part/assembly, additive print, sheet metal, injection-molded, DCC scene, web asset). Propose the artifact, profile, and kernel skill with a one-line reason. Match an existing project source when one already owns the model, so the verifier checks the real pipeline rather than a parallel rewrite. If no kernel skill exists, ask the user to install or name one.

### 3. Create the reference directory

Default to `ref/` at the repo root; allow a configured path if the repo already keeps references elsewhere. Create the directory, subdirectories, and `ref/README.md` using the layout and index columns in [modeling.md](./modeling.md); that seed is the single source for bucket names and columns. Flat files are allowed. `ref/` files are **immutable primary sources**: skills read and cite them; derived extracts and generated outputs never overwrite them. Record the authority ordering (which source wins when references conflict) in `ref/README.md`. When existing reference files need to be brought into `ref/` to make the workspace self-contained, copy them into the mapped subdirectories and record the mapping in `ref/README.md` (original path in Source); leave the originals untouched. Do not move or delete user files. For messy, conflicting, or binary references, point the user to `/ref-intake`; for existing geometry, `/model-intake`.

### 4. Write the modeling config

Use the seed in [modeling.md](./modeling.md) to write `docs/agents/modeling.md`. Fill in:

- Scope and artifact profile, unit system and coordinate-frame/datum convention, tolerance standard, criticality/safety sign-off requirement, process/material.
- Truth artifact(s) and kind, kernel skill/adapter name and version, verifier command, deliverable contract (drawing/BOM/export settings/read-back).
- Report path and renders directory.
- Default units, tolerance policy (including read-back allowance for faceted/mesh kernels), manufacturing context (process, build envelope, material).
- Reference directory path and index columns (including Authority).
- Regenerate/build command and verifier CLI override support.

### 5. Scaffold project config docs

Write the per-repo config docs that skills read when absent; keep existing files and user edits.

- **Issue tracker** → `docs/agents/issue-tracker.md`. If missing, use [templates/issue-tracker-local.md](./templates/issue-tracker-local.md) (default when there is no remote), [templates/issue-tracker-github.md](./templates/issue-tracker-github.md), [templates/issue-tracker-gitlab.md](./templates/issue-tracker-gitlab.md), or the user's one-paragraph workflow. GitHub/GitLab requires a reachable project remote (`gh repo view` / `glab repo view`); otherwise use local markdown.
- **Triage labels** → `docs/agents/triage-labels.md` from [templates/triage-labels.md](./templates/triage-labels.md). Use the five canonical role strings; accept user overrides for an existing tracker vocabulary.
- **Domain docs** → `docs/agents/domain.md` from [templates/domain.md](./templates/domain.md). Default single-context (`GLOSSARY.md` at the root + `docs/adr/`); use multi-context only when monorepo signals exist (`pnpm-workspace.yaml`, `workspaces` in `package.json`, populated `packages/*`). Leave `GLOSSARY.md` and ADRs to be created lazily by `domain-modeling`.
- **Agent guide pointer**: if `AGENTS.md` or `CLAUDE.md` exists (edit the existing one; do not create both), keep its `## Agent skills` block pointing at `docs/agents/modeling.md`, `issue-tracker.md`, `triage-labels.md`, and `domain.md`.

### 6. Scaffold the verifier

Call the Skill tool with `model-verification` and follow its `REPORT-FORMAT.md`, `CHECKS.md`, `PROFILES.md`, and [KERNEL-ADAPTER.md](../model-verification/KERNEL-ADAPTER.md). Get concrete kernel commands from the kernel's own skill or CLI help, never from this modeling skill. Create the project verifier script named in `modeling.md`. It must:

- Run the kernel headless from the model source.
- Emit the machine-readable report and the render evidence.
- Exit nonzero on FAIL, with check messages written for a model to act on.
- Accept `--model`, `--out-dir`, and `--report` overrides (or documented equivalents) so fixture runs never overwrite green evidence.
- Record its capability table and limitations (native / derivable / manual / unsupported checks, precision, location availability, read-back mode) in the project verifier notes or config, covering the selected artifact profile's checks.

The kernel's own exit code is not the verdict; the verifier parses explicit checks into the report and sets the exit code from them.

### 7. Prove the loop is live

Run the verifier on the existing model or a small placeholder source. Confirm the report parses and the renders exist. Then break one check on a scratch copy (wrong dimension, missing part, thin wall, or clearance below budget) using the `--model`/`--out-dir`/`--report` overrides, confirm the verifier goes red without touching the green output, restore or leave the fixture outside the green paths, and confirm the default run stays PASS. Never commit a broken default source.

Proving the loop only needs provisional check ids/thresholds; mark any baseline-derived setup rule as `provisional: setup` in the verifier and record it as provisional. Final check ids, thresholds, and `threshold_source` values come from the `/engineering-sheet`; after the sheet is signed (or trial-authorized with pending sign-off), rename/align the verifier checks to the sheet's verification plan and rerun. (If no sheet exists yet, the sheet step later commits and aligns them.)

### 8. Done

Done when `docs/agents/modeling.md`, the reference directory and its index, and the project config docs (`docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`) exist, and the verifier has been observed producing a report plus renders (red then green). Tell the user setup is complete, list the files written, and point them to `/engineering-sheet` as the next step.
