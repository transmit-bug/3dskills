---
name: model-verification
description: "Modeling verification contract for formal claims: authority separation, tight verifier loop, report schema, checks catalog, kernel adapter contract, and artifact profiles. Use when judging formal verification evidence, choosing checks, or defining or reusing a deterministic verifier."
---

# Model Verification

Two iron laws govern every formal verification claim:

1. **Authority separation**: the agent decides and writes code; a deterministic geometry kernel or checker adjudicates PASS/FAIL. Validation authority belongs to the verifier, never the executor's own report.
2. **Closed-loop evidence**: build -> verifier -> renders + machine-readable report -> review -> adjust. Visual + numeric **dual-track evidence** precedes any formal PASS. Informal work may use an existing command, render comparison, human acceptance, or explanation check instead.

This contract applies to formal verification and formal release evidence. Informal modeling does not need a verifier, report, or artifact profile unless the work claims formal verification.

## The tight loop

A verifier is a single deterministic headless command the agent can run in seconds:

- It exits `0` only when every check passes and nonzero on FAIL.
- It writes a report at the configured path (schema in [REPORT-FORMAT.md](./REPORT-FORMAT.md)) and at least one render view.
- Its messages are written for a model: check id, expected vs actual, location coordinates, remediation hint, reproduce command.
- It goes **red** on the defect being fixed before it goes green. A check that cannot fail is decoration.
- It accepts `--model`, `--out-dir`, and `--report` overrides so a fixture run never overwrites green evidence.

Parse the report's checks for the verdict; do not trust a kernel exit code or prose output alone. The checks catalog is in [CHECKS.md](./CHECKS.md).

## Kernel-agnostic by design

The modeling skills own the way (artifacts, obligations, report, checks). Kernel commands belong to the kernel's own skill — the tool's skill for the engine in use. Follow the contract in [KERNEL-ADAPTER.md](./KERNEL-ADAPTER.md): collect the kernel's build/verify/inspect commands, capability table, and limitations from its skill, then map output into the report. Never copy one engine's CLI into the modeling skills.

## Checks are front-loaded

Every formal verification claim embeds the obligation it owes before claiming done. Each check declares:

- a stable id (`V-01`, ...),
- what it proves and its kind (geometry validity, dimension, fit/clearance, assembly, manufacturing, evidence),
- threshold and **threshold source** (the signed or trial-authorized engineering sheet line or an indexed reference path),
- the actual measured value with coordinates when locality matters.

Thresholds are fixed in the engineering sheet before the build. Lowering one to make a check pass is a sheet revision, not a fix.

## Report and evidence contract

- [REPORT-FORMAT.md](./REPORT-FORMAT.md): report fields, status rules, verifier CLI, and model-readable messages for formal verifiers. Every check records its `method` (`kernel`, `derived`, `analytic`, `simulation`, `prototype`, `inspection`, or `manual`), and `limitations` records adapter limits such as structural-only artifact read-back or pair-only failure locations.
- [CHECKS.md](./CHECKS.md): the check catalog, including manufacturing checks (wall thickness, overhang/printability, clearance/fit, collision, tolerance stack, tool access).
- [PROFILES.md](./PROFILES.md): artifact profiles (mechanical part/assembly, additive print, sheet metal, injection-molded, DCC scene, web asset) and the checks/deliverables each profile adds on top of the base contract.
- [KERNEL-ADAPTER.md](./KERNEL-ADAPTER.md): what a kernel skill must supply and how its output maps into the report.
- For non-geometry claims, the evidence classes live in [tolerance-stack](../tolerance-stack/SKILL.md), [manufacturing-checks](../manufacturing-checks/SKILL.md), and [physics-verification](../physics-verification/SKILL.md); a verifier records their methods and evidence, it does not turn them into kernel claims.

When the verifier or build script is itself code, drive it through its public interface: a red check on a seeded defect, then green on the fixed artifact.

## Done when

For a formal verification claim, the verifier exits `0`, every check in the report passes, the report and renders exist at their configured paths, and the artifact can be rebuilt from the documented command. Anything less is not PASS; report the failing check id and location instead. Informal work is done at its declared acceptance and makes no formal PASS claim.
