## What it does

`model-verification` defines how a 3D model is judged: **authority separation** (a deterministic geometry kernel or checker, not the agent, adjudicates PASS/FAIL) and **dual-track evidence** (renders plus a machine-readable report, both required before claiming done). It is a reference, not a process: it runs no loop and produces no artifact. It carries the report schema, the checks catalog, and the kernel adapter contract.

## When to reach for it

Type `/model-verification`, or the agent reaches for it automatically when it builds, checks, or defines a verifier for a model. Use [build-verify](./build-verify.md) when you want the loop executed; reach for this skill for the rules, report shape, and check catalog underneath it.

## Report and evidence

The report records status, artifact, units, tool version, every check with threshold and threshold source plus its `method` (kernel, derived, analytic, simulation, prototype, inspection, manual), measured metrics with coordinates, render paths, limitations, and the reproduce command. A check without a threshold source is itself a finding. Verifiers accept `--model`, `--out-dir`, and `--report` overrides so fixture runs never overwrite green evidence.

## Kernel-agnostic by design

Kernel commands belong to the kernel's own skill; the modeling skills own the way. The kernel adapter contract says what a kernel skill must supply: build and inspect commands, structured verification output, exit-code semantics, capability table (native, derivable, manual, unsupported), precision and location limits, and report mapping. Checks a kernel cannot measure are recorded as manual observations or open questions, never as kernel passes. Artifact profiles (`PROFILES.md`) add the mandatory checks and deliverable read-back for mechanical parts/assemblies, additive prints, sheet metal, injection-molded parts, DCC scenes, and web assets.

## It's working if

- A seeded defect makes the verifier exit nonzero with a failing check id and location.
- PASS carries both a rendered view and a report whose every check has a threshold source.
- Verifier messages state expected vs actual so a model can act without translation.

## Where it fits

`model-verification` is the vocabulary layer underneath the modeling skills, owning the verification contract. [setup-modeling-skills](./setup-modeling-skills.md) scaffolds a verifier from it; [engineering-sheet](./engineering-sheet.md) writes its verification plan; [build-verify](./build-verify.md) drives it. The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
