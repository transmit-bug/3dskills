# Repository Guidelines

## Project Overview

`3dskills` is a kernel-agnostic skill suite for serious 3D modeling: **the modeling way** (建模之道). It translates the discipline of Matt Pocock's engineering skill system into general modeling workflows: mechanical parts and assemblies, fabrication/printing, DCC scenes, and web/real-time assets. The modeling skills own the way; each engine's concrete commands live in its own **kernel skill**.

Two iron laws govern the suite:

1. **Authority separation** — validation authority never belongs to the executor. A deterministic geometry kernel adjudicates geometry; analytic calculation, validated simulation, prototype test, or inspection adjudicates physical claims; a human owns visual/aesthetic judgement; a qualified human owns safety and trade-offs.
2. **Closed-loop evidence** — a modeling claim is done only when a loop that can fail on its defect passes with evidence proportional to the claim. Informal work uses the task's declared acceptance (existing command, render diff, human review, explanation check); formal release claims use a deterministic verifier plus **dual-track evidence** (renders plus machine-readable `report.json`). Authority runs by claim type, never by agent assertion.

Every modeling skill ships as a **triad**: operation spec + executable path + embedded verification obligation scaled to the claim. The modeling way is kernel-agnostic; tool-specific commands/quirks belong in kernel skills, not here.

## Architecture & Data Flow

The repo is a skill *system*, not a list. It follows two layers:

- **`skills/modeling/`** (16 skills): the modeling way, with a user-invoked main flow, on-ramps, and a model-invoked vocabulary layer.
  - Main flow: gather context (on-ramps `/ref-intake`, `/model-intake`, `/research`, `/prototype`, grilling) -> `/engineering-sheet` (short design brief by default; formal signed or trial-authorized sheet when formal acceptance is needed) -> `/build-verify` slices (claim-appropriate loop; deterministic verifier for formal claims) -> physical validation when needed (`/prototype-validation`) -> `/model-review` when review is wanted (full with sheet/config, lightweight otherwise) -> `/deliver-model` (informal handoff or formal release package).
  - On-ramps: `/ref-intake`, `/model-intake`, `/diagnosing-model`, `/wayfinder`, `/triage`; periodic `/improve-model-architecture`. `/setup-modeling-skills` is optional and records repo context only after confirmation.
  - Vocabulary layer (model-invoked): `model-verification` (report/checks/profiles/kernel adapter contract), `model-design`, `tolerance-stack`, `manufacturing-checks`, `physics-verification`, `model-review`, `diagnosing-model`.
- **`skills/productivity/`** (16 skills): general workflow/methodology used across fields, including `writing-for-agents` (authoring standard), `domain-modeling` (GLOSSARY/ADR), `grilling`, `research`, `prototype`, `retro`, `to-tickets`, `triage`, `wayfinder`, `wizard`, and session/teaching utilities.

Promoted buckets are `skills/modeling/` and `skills/productivity/`; every promoted skill appears in the top-level `README.md`, `.claude-plugin/plugin.json`, its bucket README, and a docs page under `docs/<bucket>/`. `skills/misc/`, `skills/in-progress/`, and `skills/deprecated/` are non-promoted (no plugin/README/docs). Skills compose by naming the skill string through the host's Skill tool; user-invoked skills are reached only by the human typing `/name`.

Data flow for a modeling run follows the work's claim: informal work goes intent/brief -> existing or chosen loop -> declared acceptance -> handoff; formal release work goes references/evidence -> signed or trial-authorized engineering sheet (provenance, tolerances, verification plan, methods, risks) -> build slice -> deterministic verifier -> `report.json` + renders -> review -> delivery package with read-back and approvals.

## Key Directories

```text
skills/modeling/<skill>/      # 16 modeling-way skills (SKILL.md, agents/openai.yaml, reference docs, templates/scripts)
skills/productivity/<skill>/  # 16 general workflow/methodology skills
skills/misc|in-progress|deprecated/
docs/modeling/<skill>.md      # human-facing docs pages for modeling skills
docs/productivity/<skill>.md  # human-facing docs pages for general skills
docs/agents/                  # repo config: modeling.md, issue-tracker.md, triage-labels.md, domain.md
docs/adr/                     # architecture decisions (project ADRs)
.agents/                      # invocation.md, writing-docs.md, install-block.md; local kernel installs under gitignored .agents/skills/
.claude-plugin/               # plugin.json + marketplace.json
scripts/                      # check-frontmatter.mjs, list-skills.sh, link-skills.sh
.out-of-scope/                # rejected concepts (one file per concept)
.scratch/                     # local-markdown issue tracker and experiment workspaces (gitignored)
```

Kernel skills are installed project-level under `.agents/skills/<kernel>` and recorded in `skills-lock.json`; the installed content is gitignored so third-party kernel licenses stay with their source. They are engine skills, not part of the modeling bucket. Modeling skill docs must stay kernel-agnostic: engine names/CLI belong in kernel skills or project adapter notes, never in `skills/modeling/` or `docs/modeling/`.

## Development Commands

No package manager build step exists for skills (Markdown + YAML); Node is only tooling for validation.

```bash
npm install                         # install dev deps (yaml) for frontmatter checks
npm run check-frontmatter           # parse every skills/*/*/SKILL.md frontmatter
npm run list-skills                 # list all SKILL.md files
bash scripts/link-skills.sh         # DEV ONLY: symlink promoted + in-progress skills into ~/.claude/skills and ~/.agents/skills
```

`link-skills.sh` replaces existing real directories of the same skill name in both destinations; run it only after confirming the target state. Plugin validation (if the Claude CLI is present): `claude plugin validate . --strict`.

Static checks used on edits:

```bash
# name == folder; invocation flag agrees with agents/openai.yaml; plugin/docs/README registration
for f in skills/*/*/SKILL.md; do d=$(basename "$(dirname "$f")"); n=$(sed -n 's/^name: *//p' "$f" | head -1); [ "$n" = "$d" ] || echo "MISMATCH $d $n"; done
jq -r '.skills[]' .claude-plugin/plugin.json | while read -r p; do [ -f "$p/SKILL.md" ] || echo "MISSING $p"; done
```

## Code Conventions & Common Patterns

### Skill structure and invocation

- Frontmatter keys: `name`, `description`, optional `disable-model-invocation`, `argument-hint`, `metadata.credits`.
- **User-invoked** (human-only entry: flows, router, setup, on-ramps): set `disable-model-invocation: true`; `description` is a one-line human summary; `agents/openai.yaml` sets `policy.allow_implicit_invocation: false`. The model never calls these with the Skill tool; instructions tell the model to route the human to `/skill-name`.
- **Model-invoked** (reference/vocabulary/review/diagnosis layers): omit the flag; `description` states what it is plus `Use when <trigger branches>`; no `policy` block in `agents/openai.yaml`.
- Name == folder name, kebab-case. Cross-skill relative links resolve inside the repo; skill bodies are written to the standard in [writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md) and its `SKILL-MECHANICS.md` (pointers, progressive disclosure, leading words, completion criteria, pruning).
- Router sync: `ask-3d` lists every modeling skill in its flow/vocabulary groups; update it and bucket READMEs when adding/renaming/removing/moving a skill.
- Docs pages follow [.agents/writing-docs.md](./.agents/writing-docs.md): `What it does`, `When to reach for it`, optional `Prerequisites`, free-form middle, `It's working if`, `Where it fits`.

### Modeling contracts (single sources of truth)

- **Verification report**: owned by `model-verification/REPORT-FORMAT.md` as the formal verification/release contract — status, artifact, units, tool, `sheet{path,revision,sha256}`, checks (`id`, `kind`, `method`, `threshold`, `threshold_source`, `actual`, `location`, `pass`, `message`, optional `evidence`), metrics, renders, reproduce command, `limitations` (read-back mode, precision, unavailable capabilities). Check `method` classes: `kernel | derived | analytic | simulation | prototype | inspection | manual`; non-kernel methods never pose as kernel passes. Informal work does not need a report unless it claims formal verification.
- **Checks / profiles / adapters**: `model-verification/CHECKS.md`, `PROFILES.md` (artifact profiles for formal claims: mechanical-part/assembly, additive-print, sheet-metal, injection-molded, dcc-scene, web-asset), `KERNEL-ADAPTER.md` (kernel capability table, read-back mode, version-skew handling, formal verifier CLI override contract `--model/--out-dir/--report`).
- **Engineering sheet / design brief**: formal sheet owned by `engineering-sheet/ENGINEERING-SHEET-FORMAT.md` — provenance (`measured | user | standard | derived | assumed`), threshold rules, method/evidence truthfulness, CTQ/tolerance stack (or `N/A — reason`), risk/assumptions, staged verification, sign-off/revision. Human signs; agent drafts/challenges; one-way doors need named human approval; agent never signs for the human. Informal work uses the non-blocking design brief in `engineering-sheet/DESIGN-BRIEF-FORMAT.md`.
- **References**: pointer-first evidence register; existing reference homes and index columns are preferred, with the `ref/` layout as a default owned by `setup-modeling-skills/modeling.md`; copy only volatile, external, or requested sources. Evidence register/extraction rules in `ref-intake`.
- **Config docs**: `setup-modeling-skills` is optional and writes `docs/agents/modeling.md` only after explicit confirmation, recording existing sources/commands/reference locations plus formal verification fields only when needed. Project config seeds from `setup-modeling-skills/templates/` (`issue-tracker-*.md`, `triage-labels.md`, `domain.md`) are written only when the workflow needs them. Missing config falls back to local `.scratch/<feature-slug>/` and single-context domain docs.

### Scripts and state

- Bash templates use `set -euo pipefail`; print `KEY=VALUE` for agent parsing; keep frozen library code above an explicit marker; CLI overrides so fixtures never overwrite green evidence.
- State lives in repo files as the repo's conventions dictate: `GLOSSARY.md` + `docs/adr/`, `.scratch/<feature-slug>/` (local issue/spec/brief/sheet/validation records), reference sources indexed in place (copied only when needed), and the project's artifact/output location. Derived extracts never overwrite references.
- No engine CLI/name in `skills/modeling/` or `docs/modeling/`; test automation relies on claim-appropriate red-capable loops (and formal dual-track evidence) rather than assertions of done.

## Important Files

- `skills/modeling/ask-3d/SKILL.md` — router over modeling flows, on-ramps, vocabulary, and general skills.
- `skills/modeling/setup-modeling-skills/SKILL.md` + `modeling.md` + `templates/` — optional repo context: existing sources and commands, reference locations, formal verification fields when needed, and `docs/agents/` config seeds.
- `skills/modeling/engineering-sheet/SKILL.md` + `DESIGN-BRIEF-FORMAT.md` + `ENGINEERING-SHEET-FORMAT.md` — the commitment point: brief by default, formal sheet when needed.
- `skills/modeling/model-verification/` — `REPORT-FORMAT.md`, `CHECKS.md`, `PROFILES.md`, `KERNEL-ADAPTER.md` (verification contract).
- `skills/modeling/build-verify/SKILL.md`, `model-review/SKILL.md`, `deliver-model/SKILL.md`, `diagnosing-model/SKILL.md`, `ref-intake/SKILL.md`, `model-intake/SKILL.md`, `prototype-validation/SKILL.md`, `improve-model-architecture/SKILL.md` — core flows.
- `skills/modeling/model-design/SKILL.md`, `tolerance-stack/SKILL.md`, `manufacturing-checks/SKILL.md`, `physics-verification/SKILL.md` — vocabulary/reference layer.
- `skills/productivity/writing-for-agents/SKILL.md` + `SKILL-MECHANICS.md` — normative authoring standard.
- `skills/productivity/domain-modeling/SKILL.md` + `GLOSSARY-FORMAT.md` + `ADR-FORMAT.md` — domain-model/ADR discipline.
- `docs/agents/modeling.md`, `issue-tracker.md`, `triage-labels.md`, `domain.md` — repo configuration read by skills.
- `.claude-plugin/plugin.json` — 32 promoted skills; `skills/*/README.md` — bucket indexes; `README.md` — top-level index.
- `.agents/invocation.md`, `.agents/writing-docs.md`, `.agents/install-block.md` — repository authoring/install conventions.
- `skills-lock.json` — locks the source/commit/hash of project-installed kernel skills; the kernel skill content itself lives locally under gitignored `.agents/skills/<kernel>/` and remains under its own license.

## Runtime/Tooling Preferences

- Skills and docs are Markdown + YAML, agent-runtime agnostic (Claude Code, Codex, and compatible harnesses). The suite composes through the host Skill tool; no runtime package dependency.
- Node 22 + npm for `scripts/check-frontmatter.mjs` (`yaml` devDependency); bash for `list-skills.sh` / `link-skills.sh`; CI `.github/workflows/check.yml` runs the frontmatter check.
- Modeling skills stay kernel-agnostic; each kernel is installed as its own skill under `.agents/skills/<kernel>` and listed in `skills-lock.json`. Record kernel skill commit + CLI/MCP binary version in `docs/agents/modeling.md` and handle version skew per `KERNEL-ADAPTER.md`.
- Run dynamic experiments and cold validity tests in `.scratch/` workspaces (gitignored); keep generated artifacts/reports out of commits unless explicitly part of docs.

## Testing & QA

- **Repository checks (run after every edit):** `npm run check-frontmatter`; skill name == folder; user-invoked flag matches `agents/openai.yaml` policy; plugin/docs/README/bucket registration complete; relative links resolve; code fences paired; no engine binding in `skills/modeling/` or `docs/modeling/`; router (`ask-3d`) lists all modeling skills.
- **Authoring audit:** pass changed skills/docs through `skills/productivity/writing-for-agents` (invocation mode, pointer triggers, progressive disclosure, single-source ownership, completion criteria, no no-ops); use a fresh-context subagent reviewer for larger changes.
- **Suite validation:** cold-start subagent trials in isolated `.scratch/` workspaces exercise both the informal main flow (no config/ref/verifier; existing script/render/human acceptance) and the formal flow (refs/intake -> sheet -> verifier -> review -> delivery) with green runs, seeded red fixtures, and an external kernel skill; record verdicts, evidence paths, and skill gaps. Formal verifier red/green must use `--model/--out-dir/--report` overrides so green evidence is never overwritten.
- **Evidence standard:** informal claims are done when the task's declared acceptance passes with honest evidence; formal release claims are done only when the deterministic verifier passes and the artifacts exist (renders + `report.json`, STEP/STL/3MF/`.blend`/GLB as declared). Manual/simulation/prototype evidence names its method, observer/source, and evidence path; unresolved thresholds/capabilities stay pending or staged, never pass.

## Agent skills

### Issue tracker

Issues and specs live as local markdown under `.scratch/<feature-slug>/` (or the tracker configured in `docs/agents/issue-tracker.md`).

### Triage labels

Five canonical triage roles (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`) map to the project's tracker strings via `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the repo root plus ADRs in `docs/adr/`. Consumer rules live in `docs/agents/domain.md`.

### Modeling config

Optional per-repo context lives in `docs/agents/modeling.md`: existing model sources and commands, reference locations, units, and kernel/tool versions; formal verification fields (artifact profile, truth artifact, verifier command, report/renders paths, units/tolerances, deliverable contract) are filled only when formal verification is needed.
