# Modeling

Skills for serious 3D modeling: the **modeling way** (建模之道), governed by the two iron laws in [AGENTS.md](../../AGENTS.md): authority separation and closed-loop evidence proportional to the claim. Each modeling skill ships as operation spec + executable path + embedded verification obligation scaled to the claim. The suite is kernel-agnostic: concrete engine commands live in each kernel's own skill.

One recommended main flow plus composable on-ramps and vocabulary; formal release verification is a depth chosen by the work's claim, not a repository mode.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[ask-3d](./ask-3d/SKILL.md)**: Router over the modeling skills: main flow, on-ramps, vocabulary layer, standalone.
- **[setup-modeling-skills](./setup-modeling-skills/SKILL.md)**: Optionally record repo context: existing sources and commands, reference locations, optional formal verification fields, and project config docs after confirmation.
- **[ref-intake](./ref-intake/SKILL.md)**: Pointer-first reference registration: index in place, extract load-bearing values, reconcile conflicts and gaps.
- **[model-intake](./model-intake/SKILL.md)**: Intake existing/legacy/as-built geometry: short inventory, optional measured baseline, frozen edit vs parametric rebuild.
- **[engineering-sheet](./engineering-sheet/SKILL.md)**: Commit the target: a short design brief by default, or a signed or trial-authorized engineering sheet when formal acceptance is needed.
- **[build-verify](./build-verify/SKILL.md)**: Build a slice and close its feedback loop: existing commands, renders, and human/script acceptance, or the deterministic verifier loop for formal claims.
- **[deliver-model](./deliver-model/SKILL.md)**: Package a handoff: files, notes, and limitations; add formal release evidence, read-back, and approvals when formal delivery is claimed.
- **[prototype-validation](./prototype-validation/SKILL.md)**: Plan and record physical validation when kernel or simulation cannot settle a physical question.
- **[improve-model-architecture](./improve-model-architecture/SKILL.md)**: Survey deepening opportunities (parameters, datums, seams, checks); candidates and decisions, not geometry edits.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[model-verification](./model-verification/SKILL.md)**: Formal verification contract: authority separation, tight loop, report schema, checks catalog, kernel adapter contract, artifact profiles.
- **[model-review](./model-review/SKILL.md)**: Two-axis review in parallel: Standards (conventions + smells) and Sheet; lightweight read-only review without config/sheet.
- **[diagnosing-model](./diagnosing-model/SKILL.md)**: Tight-loop diagnosis gate for hard modeling failures.
- **[model-design](./model-design/SKILL.md)**: Design-intent vocabulary: governing parameters, datums, interface seams, rebuild robustness, configurations.
- **[tolerance-stack](./tolerance-stack/SKILL.md)**: Critical characteristics, tolerance stack-ups, fits, thermal/measurement uncertainty, inspectability.
- **[manufacturing-checks](./manufacturing-checks/SKILL.md)**: Process profiles, DFM/DFA checks, deliverable contract, one-way-door approvals.
- **[physics-verification](./physics-verification/SKILL.md)**: Authority by claim type; analytic, simulation, prototype, inspection evidence and margins.
