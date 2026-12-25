# Kernel Adapter Contract

The modeling skills own the **way**: truth artifact choice, verification obligations, report schema, checks, and gates. Kernel commands (the **tool**) belong to the kernel's own skill. A modeling skill never hardcodes a specific engine's CLI; it reads the kernel skill installed for the workspace and maps its output into the report contract. This contract applies when a project verifier is built or reused for formal verification; informal scripts need not implement these flags.

## What a kernel skill or adapter must provide

When setup or a verifier builder needs a kernel, collect these facts from the kernel's own skill (or CLI help/spec output) and record them in the project verifier:

- **Build / evaluate command**: source -> truth artifact, headless and deterministic.
- **Verification output**: machine-readable result (JSON or parseable text) covering per-part validity, dimensions, volume, contacts/interference, distances/clearance, and render outputs.
- **Read-back / inspect command**: independently open and measure the exported truth artifact. State whether read-back is full geometric read-back or structural/metadata-only (file header, unit, solid count); structural-only read-back does not prove the geometry survived export and is recorded in the report's `limitations`.
- **Exit-code semantics**: state whether failure states still exit `0`; the verifier must parse explicit checks and set its own exit code.
- **Capability table**: for each kind in `CHECKS.md`, is it `native` (kernel query), `derivable` (computed from structured output), `manual` (recorded observation), or `unsupported` (open question / out of scope)?
- **Limits and precision**: units, decimal precision of printed values, instance vs named-part naming, coplanar-contact behavior, whether interference output includes coordinates, faceting/approximation allowances.
- **Location fallback**: what coordinates are available when a check fails. If the kernel returns only a part pair, record the pair and state the method used.
- **Fixture CLI**: the project build/verify commands accept `--model`, `--out-dir`, and `--report` overrides (see `REPORT-FORMAT.md`) so red fixtures never overwrite green evidence.

## Report mapping

The adapter maps kernel output into `REPORT-FORMAT.md`:

- checks get stable ids matching the engineering sheet's verification plan, with `threshold`, `threshold_source`, `actual`, `pass`, and model-readable `message`;
- checks the kernel cannot measure are recorded as `manual` observations (or another declared `method`) or raised as open questions, never as kernel passes;
- adapter limits (read-back mode, pair-only locations, precision rounding, unavailable capabilities, scaling quirks) are recorded in the report's `limitations` list with the affected check ids;
- metrics record units, bounds, volume, per-part summary, clearances/contacts, and any design-specific measurements;
- renders list the actual view files produced;
- `reproduce_command` re-runs build plus verification.

## Finding the kernel skill

Look for a skill or reference installed in the workspace (for example under `.agents/skills/<kernel>/`), the project's own build scripts, and the kernel CLI's help/spec output. If no kernel skill exists and the kernel details cannot be discovered, stop and ask the user to install or name the kernel skill; do not invent commands.

Engine-specific bugs and quirks belong in that engine's skill, not in the modeling skills: record the limitation in the project adapter section or modeling config so the verifier handles it without contaminating the kernel-agnostic skills.

Kernel skill and binary versions can skew: record the kernel skill's version/commit and the CLI/MCP binary version in `docs/agents/modeling.md`, and check advertised commands/flags against the kernel's `--version`/`--help`. When a skill names a command or flag the installed kernel rejects, verify against the kernel CLI help/spec output, use the nearest verified supported command, record the version skew and missing capability in the project adapter notes/report `limitations`, and tell the user what upgrade or build closes the gap. Report the kernel-skill gap without copying engine commands into the modeling skills.
