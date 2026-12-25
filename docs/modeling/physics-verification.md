## What it does

`physics-verification` is the discipline for proving physical function beyond geometric validity: strength, stiffness, buckling, fatigue, modal, thermal, flow, life, and motion. It assigns **authority by claim type**: analytic/standard calculation for simple physics, simulation for complex behavior with assumptions and convergence, prototype test for physical evidence, inspection for produced parts, and a qualified human for safety-critical acceptance.

Its defining constraint: a geometry kernel cannot decide whether a part breaks, overheats, or lasts, and simulation alone is not proof; assumptions, boundary conditions, and material data are where errors live. Work with no physical claim records `N/A — no physical claim` and is not asked for simulation evidence.

## When to reach for it

Type `/physics-verification`, or the agent reaches for it automatically when a requirement or claim involves loads, temperature, flow, vibration, life, or motion. For fitting/tolerance evidence, use [tolerance-stack](./tolerance-stack.md); for report schema and method fields, use [model-verification](./model-verification.md).

## Why evidence follows the claim

Different physical claims earn evidence differently: a simple load may be settled by a hand calculation; a coupled thermal or flow problem needs simulation with stated inputs, boundaries, and convergence; a physical failure mode may need a prototype test; produced parts are verified by inspection. Every class carries its inputs, assumptions, uncertainty, margin/factor of safety, and a cross-check. The [skill](../../skills/modeling/physics-verification/SKILL.md) owns the evidence classes, required fields, and report method rules; the point here is that evidence you cannot justify cannot support the claim.

## It's working if

- When it applies, every physical claim has a method, assumptions, margin, and evidence or cross-check, unverified assumptions are open questions, and safety-critical claims are gated on qualified human approval.
- When it does not apply, `N/A — no physical claim` is recorded and no simulation or test is invented.

## Where it fits

`physics-verification` is the evidence vocabulary under [engineering-sheet](./engineering-sheet.md), [tolerance-stack](./tolerance-stack.md), and [build-verify](./build-verify.md) when physical claims exist. Artifact profiles live in [model-verification](./model-verification.md). The [modeling bucket README](../../skills/modeling/README.md) lists the full set.
