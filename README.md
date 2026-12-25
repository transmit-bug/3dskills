# 3dskills: Skills for Serious 3D Modeling

Agent skills for **the modeling way** (建模之道): a kernel-agnostic skill suite for serious 3D modeling — parts, assemblies, fabrication, scenes, and web assets. Concrete engine commands live in each kernel's own skill; this suite owns the way.

The goal: define what it takes for a 3D model to be seriously advanced, at the depth the work's claim requires. Every modeling skill ships as a triad: **operation spec + executable path + embedded verification obligation scaled to the claim**.

Two iron laws govern the suite:

1. **Authority separation**: validation authority never belongs to the executor. Each claim type has its own authority: a deterministic geometry kernel for geometry, analytic calculation or validated simulation or physical test for physical claims, inspection for produced parts, a human for visual/aesthetic judgement, and a qualified human for safety and trade-offs.
2. **Closed-loop evidence**: a claim is settled by a loop that can fail on its defect, with evidence proportional to the claim. Informal work may finish at a runnable script, a render review, human acceptance, or an explanation check; formal release claims add a deterministic verifier, profile-required renders, machine-readable `report.json`, review, and read-back.

The suite follows one recommended main flow plus composable on-ramps and model-invoked vocabulary; there is no repository mode. The full vision, architecture, and conventions live in [AGENTS.md](./AGENTS.md). The bar for new skills is in [SCOPE.md](./SCOPE.md), and the shared vocabulary is in [GLOSSARY.md](./GLOSSARY.md).

## Layout

Skills are organised into bucket folders under `skills/`:

- [`modeling/`](./skills/modeling/README.md): the modeling-way skills (16)
- [`productivity/`](./skills/productivity/README.md): general workflow and methodology skills (16), including the authoring standard and domain-modeling discipline
- [`misc/`](./skills/misc/README.md): kept around but rarely used, not promoted
- [`in-progress/`](./skills/in-progress/README.md): beta skills, not shipped in the plugin
- [`deprecated/`](./skills/deprecated/README.md): retired skills

Promoted buckets (`modeling/`, `productivity/`) appear in the top-level README and `.claude-plugin/plugin.json`; `misc/`, `in-progress/`, and `deprecated/` do not. Each promoted skill also has a human-facing page under `docs/<bucket>/`.

```text
3dskills/
├── AGENTS.md              # repository guidelines: vision, architecture, conventions
├── README.md
├── SCOPE.md               # the bar for new skills
├── GLOSSARY.md            # modeling-way vocabulary
├── .agents/               # invocation, writing-docs, install block (kernel skills install locally, gitignored)
├── .claude-plugin/        # plugin and marketplace manifests
├── docs/                  # ADRs, agent config, docs pages per promoted skill
├── scripts/               # frontmatter check, list-skills, link-skills
└── skills/
    ├── modeling/          # 16 modeling-way skills
    ├── productivity/      # 16 general workflow skills
    ├── misc/
    ├── in-progress/
    └── deprecated/
```

## Modeling skills

- [ask-3d](./docs/modeling/ask-3d.md): route to the right modeling skill, on-ramp, or flow step.
- [setup-modeling-skills](./docs/modeling/setup-modeling-skills.md): optionally record repo context: existing sources and commands, reference locations, formal verification fields when needed, and project config docs.
- [ref-intake](./docs/modeling/ref-intake.md): pointer-first reference registration: index in place, extract load-bearing values, reconcile conflicts.
- [model-intake](./docs/modeling/model-intake.md): intake existing/legacy/as-built geometry with a short inventory, optional baseline, and rebuild strategy.
- [engineering-sheet](./docs/modeling/engineering-sheet.md): commit the target: a short design brief, or a signed or trial-authorized engineering sheet when formal acceptance is needed.
- [build-verify](./docs/modeling/build-verify.md): build a slice and close its loop: existing commands, renders, and human/script acceptance, or the deterministic verifier for formal claims.
- [model-review](./docs/modeling/model-review.md): two-axis review — Standards and Sheet; lightweight read-only review without config/sheet.
- [deliver-model](./docs/modeling/deliver-model.md): package a handoff with files, notes, and limitations; formal release evidence, read-back, and approvals when formal delivery is claimed.
- [diagnosing-model](./docs/modeling/diagnosing-model.md): tight-loop diagnosis gate for hard modeling failures.
- [prototype-validation](./docs/modeling/prototype-validation.md): physical validation plan, measurements, correlation, and revision triggers when a physical question remains.
- [improve-model-architecture](./docs/modeling/improve-model-architecture.md): survey deepening opportunities in a model; candidates and decisions, not geometry edits.
- [model-verification](./docs/modeling/model-verification.md): formal verification contract: authority separation, verifier loop, report schema, checks catalog, kernel adapter contract, artifact profiles.
- [model-design](./docs/modeling/model-design.md): design-intent vocabulary — governing parameters, datums, interface seams, rebuild robustness, configurations.
- [tolerance-stack](./docs/modeling/tolerance-stack.md): critical characteristics, tolerance stack-ups, fits, uncertainty, inspectability.
- [manufacturing-checks](./docs/modeling/manufacturing-checks.md): process profiles, DFM/DFA checks, deliverable contract, one-way-door approvals.
- [physics-verification](./docs/modeling/physics-verification.md): authority by claim type; analytic, simulation, prototype, and inspection evidence.

## General skills

- [writing-for-agents](./docs/productivity/writing-for-agents.md): authoring standard for skills, AGENTS.md/CLAUDE.md, and docs reached by pointers.
- [domain-modeling](./docs/productivity/domain-modeling.md): glossary, ADRs, and domain-language discipline.
- [grilling](./docs/productivity/grilling.md): interview primitive; [grill-me](./docs/productivity/grill-me.md) and [grill-with-docs](./docs/productivity/grill-with-docs.md) are its front doors.
- [research](./docs/productivity/research.md): cited primary-source research notes.
- [prototype](./docs/productivity/prototype.md): throwaway prototype to answer a design question.
- [retro](./docs/productivity/retro.md): turn hard-session friction into durable checks/rules.
- [to-tickets](./docs/productivity/to-tickets.md): vertical tracer-bullet slicing.
- [triage](./docs/productivity/triage.md): issue/PR triage roles and briefs.
- [wayfinder](./docs/productivity/wayfinder.md): decision tickets for huge foggy efforts.
- [wizard](./docs/productivity/wizard.md): interactive bash wizard for human-only steps.
- [handoff](./docs/productivity/handoff.md), [teach](./docs/productivity/teach.md), [to-questionnaire](./docs/productivity/to-questionnaire.md), [wait-what](./docs/productivity/wait-what.md): session handoff, teaching, outbound questionnaires, and message repair.

## Install

Local development: link every promoted and in-progress skill into `~/.claude/skills` and `~/.agents/skills`:

```bash
scripts/link-skills.sh
```

`link-skills.sh` replaces existing real directories of the same skill name in those destinations. For modeling work, also install the kernel skill for your engine (for example via `npx skills add <kernel-repo>`) — kernel skills provide engine commands and are separate from this suite.

Shared install (once the repo has a published remote):

```bash
npx skills@latest add <owner>/3dskills -a <agent>
```

## References and credit

The modeling way was inspired by [mattpocock/skills](https://github.com/mattpocock/skills); its general workflow skills and repository tooling are retained here under the MIT license (see [LICENSE](./LICENSE)). Key modeling reference projects:

- [hasanyahsitr/chamfer](https://github.com/hasanyahsitr/chamfer): verification-first CAD architecture, deterministic kernel adjudication, analytic manufacturing DRC.
- [solidsight](https://github.com/VortexJer/AISight/tree/main/solidsight): closed-loop build + render + machine-readable `report.json`.
- [earthtojake/text-to-cad](https://github.com/earthtojake/text-to-cad): modeling pipeline decomposed into skills with scripts and verification.
- [BaratiLab/mechanical-engineering-skills](https://github.com/BaratiLab/mechanical-engineering-skills): checks front-loaded into each skill.
- [makchiho/awesome-3d-skills](https://github.com/makchiho/awesome-3d-skills): 3D MCP servers and skills candidate pool; choose by truth artifact.
- [kai-chop/blender-industrial-kit](https://github.com/kai-chop/blender-industrial-kit): role-separated pipeline and engineering-sheet commitment point.
