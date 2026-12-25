## What it does

`model-verification` defines the contract for **formal** verification of a 3D model: **authority separation** (a deterministic geometry kernel or checker, not the agent, adjudicates PASS/FAIL) and **dual-track evidence** (renders plus a machine-readable report) for formal claims. It is a reference, not a process: it runs no loop and produces no artifact. It carries the report schema, checks catalog, artifact profiles, and kernel adapter contract.

Its defining constraint: this contract applies when the work claims formal verification or release. Informal work can use existing commands, renders, scripts, human acceptance, or explanation checks without a report or artifact profile.

## When to reach for it

Type `/model-verification`, or the agent reaches for it automatically when judging formal verification evidence, choosing checks, or defining or reusing a deterministic verifier. Use [build-verify](./build-verify.md) when you want the loop executed; reach for this skill for the rules underneath it.

## Report and evidence

The report records status, artifact, units, tool version, every check with threshold and threshold source plus its `method` (kernel, derived, analytic, simulation, prototype, inspection, manual), measured metrics with coordinates, render paths, limitations, and the reproduce command. A check without a threshold source is itself a finding. Formal verifiers accept `--model`, `--out-dir`, and `--report` overrides when fixture runs would overwrite green evidence.

## Kernel-agnostic by design

Kernel commands belong to the kernel's own skill; the modeling skills own the way. The kernel adapter contract says what a kernel skill must supply for a formal verifier: build and inspect commands, structured verification output, exit-code semantics, capability table, precision and location limits, and report mapping. Checks a kernel cannot measure are recorded as manual observations or open questions, never as kernel passes. Artifact profiles (`PROFILES.md`) add mandatory checks and deliverable read-back for formal claims covering mechanical parts/assemblies, additive prints, sheet metal, injection-molded parts, DCC scenes, and web assets.

## It's working if

- For a formal claim, a seeded defect makes the verifier exit nonzero with a failing check id and location.
- Formal PASS carries both a rendered view and a report whose every check has a threshold source.
- Informal work does not fabricate a report or claim formal PASS; verifier messages state expected vs actual so a model can act without translation.

## Where it fits

`model-verification` is the formal verification vocabulary underneath the modeling skills. [setup-modeling-skills](./setup-modeling-skills.md) may scaffold a verifier from it; [engineering-sheet](./engineering-sheet.md) writes its verification plan; [build-verify](./build-verify.md) drives it. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
