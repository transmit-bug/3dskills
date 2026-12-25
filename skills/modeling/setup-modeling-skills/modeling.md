# Modeling Config

Per-repo context the modeling skills read. Edit this file directly when the toolchain or defaults change. Everything here is optional for informal modeling; formal verification uses the fields marked below.

## Existing model and commands

- Existing model source(s): `<paths>` (the project's canonical source, if one exists)
- Existing output(s): `<paths and formats>`
- Build/regenerate command: `<command that produces the artifact from a clean checkout; or none>`
- Existing check/verify command: `<command; or none>` (reuse this instead of creating a second verifier)
- Units and conventions: `mm` (or project unit), coordinate frame/axes/up convention, origin/datum convention.

## References

- Reference locations: `<existing paths such as knowledge/, docs/, ref/, or URLs; or none>` (indexed in place; pointer-first)
- Reference directory (optional copy target): `ref/` (use only when the repo lacks a reference home or a volatile/external source needs a copy)
- Index location and columns: `<path>` (default columns when creating fresh: `File | Source | Version/Date | Authority | Constrains | Notes`)
- Default bucket names when creating a fresh `ref/`: `drawings/`, `specs/`, `standards/`, `datasheets/`, `measurements/`, `images/`
- Extraction record: `<path resolved from tracker/repo; local fallback <feature-dir>/ref-intake.md>`
- Dimension provenance values: `measured`, `user`, `standard`, `derived` (formula + input ids), `assumed` (assumed requires an open question in a formal sheet)

## Kernel and tools

- Kernel / skill: `<kernel name + version; CLI/MCP binary version; kernel skill location + version/commit; whether skill and binary match>` or `none recorded`
- Version-skew notes: `<commands/flags advertised by the kernel skill but missing or different in the installed kernel; fallback used>`
- Capability notes (when a verifier exists): `<native / derivable / manual / unsupported checks; precision; location availability; read-back mode; kernel quirks>`

## Formal verification (fill only when the work needs formal acceptance)

- Artifact profile(s): `<mechanical-part | mechanical-assembly | additive-print | sheet-metal | injection-molded | dcc-scene | web-asset; see model-verification/PROFILES.md>`
- Truth artifact(s): `output/<name>.<ext>` (primary), plus any consumer-facing format.
- Tolerance standard: `<ISO / ASME Y14.5 / other; citation | not-applicable>`
- Criticality and sign-off: `<normal | safety-critical | regulatory; who must sign; one-way-door approver | not-applicable>`
- Process / material / build envelope: `<process, material, envelope, surface/finish | not-applicable>`
- Deliverable contract: `<drawing / BOM / annotations / export settings / units/frame/naming; read-back requirement (geometric or structural) | not-applicable>`
- Verifier command: `./verify-model.sh` (or existing check command above)
- Verifier CLI overrides: `--model`, `--out-dir`, `--report` (or documented equivalents; required when fixture runs would overwrite green evidence)
- Report path: `output/report.json`
- Renders directory: `output/renders/`
- Render views: `quad`, `iso` (or profile-required views)
- Linear tolerance: `<e.g. ±0.01 mm for native kernel dimensions | not-applicable>`
- Read-back allowance: `<e.g. ±0.2 mm for faceted/mesh approximations; record why | not-applicable>`
- Known simplifications: `<link to the reference or section that records them | not-applicable>`

## Notes

- Informal work uses the task's declared acceptance; formal checks and thresholds come from the signed or trial-authorized engineering sheet, with each threshold citing its sheet line or an indexed reference entry.
- Sections marked `not-applicable` or omitted with `N/A — <reason>` are valid and are not findings.
- Issue tracker config: `docs/agents/issue-tracker.md` when present; otherwise local markdown under `.scratch/<feature-slug>/`.
