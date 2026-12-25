# Modeling

Skills for serious 3D modeling: the **modeling way** (建模之道), governed by the two iron laws in [AGENTS.md](../../AGENTS.md): authority separation and closed-loop dual-track evidence. Each modeling skill ships as operation spec + executable path + embedded verification obligation. The suite is kernel-agnostic: concrete engine commands live in each kernel's own skill.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[ask-3d](./ask-3d/SKILL.md)**: Router over the modeling skills: main flow, on-ramps, vocabulary layer, standalone.
- **[setup-modeling-skills](./setup-modeling-skills/SKILL.md)**: Configure the repo for modeling: artifact profile, truth artifact, kernel skill, verifier, `ref/` directory, units and tolerances. Run once per repo.
- **[ref-intake](./ref-intake/SKILL.md)**: Collect, index, extract, and reconcile references into the workspace evidence register.
- **[model-intake](./model-intake/SKILL.md)**: Intake existing/legacy/as-built geometry: baseline, units/frame, frozen edit vs parametric rebuild.
- **[engineering-sheet](./engineering-sheet/SKILL.md)**: Draft and sign the modeling commitment point: references, provenance, tolerances, interfaces, risks, verification plan.
- **[build-verify](./build-verify/SKILL.md)**: Build a slice and drive the deterministic verifier loop to PASS with renders and report evidence.
- **[deliver-model](./deliver-model/SKILL.md)**: Package verified artifacts, renders, report, sheet, deviations, read-back, and one-way-door approvals.
- **[prototype-validation](./prototype-validation/SKILL.md)**: Plan and record physical validation: sample build, measurements, correlation, and revision triggers.
- **[improve-model-architecture](./improve-model-architecture/SKILL.md)**: Survey deepening opportunities (parameters, datums, seams, checks); candidates and decisions, not geometry edits.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[model-verification](./model-verification/SKILL.md)**: Verification discipline: authority separation, tight loop, report schema, checks catalog, kernel adapter contract, artifact profiles.
- **[model-review](./model-review/SKILL.md)**: Two-axis review in parallel: Standards (conventions + smells) and Sheet.
- **[diagnosing-model](./diagnosing-model/SKILL.md)**: Tight-loop diagnosis gate for hard modeling failures.
- **[model-design](./model-design/SKILL.md)**: Design-intent vocabulary: governing parameters, datums, interface seams, rebuild robustness, configurations.
- **[tolerance-stack](./tolerance-stack/SKILL.md)**: Critical characteristics, tolerance stack-ups, fits, thermal/measurement uncertainty, inspectability.
- **[manufacturing-checks](./manufacturing-checks/SKILL.md)**: Process profiles, DFM/DFA checks, deliverable contract, one-way-door approvals.
- **[physics-verification](./physics-verification/SKILL.md)**: Authority by claim type; analytic, simulation, prototype, inspection evidence and margins.
