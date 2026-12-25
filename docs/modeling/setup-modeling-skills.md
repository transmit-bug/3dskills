## What it does

`setup-modeling-skills` writes the per-repo configuration every skill reads: the artifact profile, truth artifact and kernel skill, the verifier command, deliverable contract, units and tolerances, the `ref/` directory, and the project config docs (`docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md`). It is prompt-driven, not a script: it explores the repo and installed kernel skills, proposes the toolchain and defaults, and waits for confirmation before writing. In a fresh workspace it bootstraps local-markdown tracker defaults, single-context domain docs, and copies candidate reference files into `ref/` with their source recorded.

## When to reach for it

You invoke this by typing `/setup-modeling-skills`, and the agent won't reach for it on its own. Reach for it once per repo before the first modeling skill run, when `docs/agents/modeling.md`, the project config docs, or the reference directory is missing and other skills tell you to run it.

## The reference directory and config docs

`ref/` is the workspace's **evidence register**: immutable primary sources indexed with source, version/date, authority, and constraints; skills cite entries by path and conflicting values become open questions. The layout and index columns live in the skill's `modeling.md` seed. Tracker, triage-label, and domain-doc seeds live in the skill's `templates/` and are written only when absent.

## The truth artifact drives the kernel

The consumer's required artifact picks the kernel skill: STEP goes to a parametric B-rep kernel, STL/3MF to a mesh/print kernel, `.blend` to a headless scene kernel, web scenes to a scene build, drawings to drawing export. Kernel commands live in that kernel's own skill; the modeling skills only exchange truth artifacts and report contracts. Setup scaffolds the verifier and proves the loop by making it fail on a seeded defect, then pass on the restored source.

## It's working if

- `docs/agents/modeling.md` names the truth artifact, kernel skill, verifier command, units, tolerances, and reference directory path.
- `docs/agents/issue-tracker.md`, `triage-labels.md`, and `domain.md` exist with the repo's tracker/label/domain conventions; `ref/README.md` indexes the references and their sources.
- The declared verifier has produced a report and a render, has failed on a deliberate defect without overwriting green evidence, and passes on the default source.

## Where it fits

`setup-modeling-skills` is the **run-once setup** precondition for the modeling flow. Its consumer is [engineering-sheet](./engineering-sheet.md); [model-verification](./model-verification.md) defines the report and checks the verifier it scaffolds; [build-verify](./build-verify.md) runs the loop setup proved live. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
