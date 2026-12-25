# Modeling Config

Per-repo configuration the modeling skills read. Edit this file directly when the toolchain or defaults change.

## Scope and artifact profile

- Artifact profile(s): `<mechanical-part | mechanical-assembly | additive-print | sheet-metal | injection-molded | dcc-scene | web-asset; see model-verification/PROFILES.md>`
- Unit system and convention: `mm` (or project unit), coordinate frame/axes/up convention, origin/datum convention.
- Tolerance standard: `<ISO / ASME Y14.5 / other; citation>`
- Criticality and sign-off: `<normal | safety-critical | regulatory; who must sign; one-way-door approver>`
- Process / material / build envelope: `<process, material, envelope, surface/finish>`

## Truth artifact and deliverables

- Truth artifact(s): `output/<name>.<ext>` (primary), plus any consumer-facing format.
- Source of truth: `model/<name>.<ext>` (the project's canonical modeling source).
- Rebuild command: `<command that produces the artifact from a clean checkout>`
- Deliverable contract: `<drawing / BOM / annotations / export settings / units/frame/naming; read-back requirement (geometric or structural)>`

## Kernel and verifier

- Kernel / skill: `<kernel name + version; CLI/MCP binary version; kernel skill location + version/commit; whether skill and binary match>` — kernel commands live in that skill or its CLI docs.
- Version-skew notes: `<commands/flags advertised by the kernel skill but missing or different in the installed kernel; fallback used>`
- Verifier command: `./verify-model.sh`
- Verifier CLI overrides: `--model`, `--out-dir`, `--report` (or documented equivalents)
- Report path: `output/report.json`
- Renders directory: `output/renders/`
- Render views: `quad`, `iso` (or profile-required views)
- Capability notes: `<native / derivable / manual / unsupported checks; precision; location availability; read-back mode; kernel quirks>`

## Units, tolerances, and manufacturing

- Units: `mm`
- Linear tolerance: `<e.g. ±0.01 mm for native kernel dimensions>`
- Read-back allowance: `<e.g. ±0.2 mm for faceted/mesh approximations; record why>`
- Manufacturing context: `<process, material, build envelope, mating environment>`
- Known simplifications: `<link to the reference or section that records them>`

## Reference inputs

- Reference directory: `ref/` (subdirectories: `drawings/`, `specs/`, `standards/`, `datasheets/`, `measurements/`, `images/`)
- Index: `ref/README.md` (`File | Source | Version/Date | Authority | Constrains | Notes`)
- Extraction record: `<feature-dir>/ref-intake.md` (local markdown tracker)
- Dimension provenance values: `measured`, `user`, `standard`, `derived` (formula + input ids), `assumed` (assumed requires an open question in the engineering sheet)

## Notes

- Checks and thresholds come from the signed engineering sheet, with each threshold citing its sheet line or `ref/` entry.
- Issue tracker config: `docs/agents/issue-tracker.md` when present; otherwise local markdown under `.scratch/<feature-slug>/`.
