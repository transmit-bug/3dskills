# 0002. Prune coding-domain skills and promote general skills

## Status

Accepted. Supersedes the `engineering/` bucket decision in [ADR-0001](./0001-mirror-mattpocock-skills-layout.md).

## Context

The modeling suite (16 skills) is complete enough to be the suite's core. The copied Matt Pocock engineering skills (20) were a reference for programming work; several are superseded by modeling equivalents, while a handful are general methodologies the modeling flows and router reuse (domain modeling, grilling with docs, research, prototype, retro, triage, wayfinder, wizard, to-tickets). Keeping the coding-only skills and the `engineering/` bucket adds dead docs, misleading flows, and stale references.

## Decision

- Delete the coding-only skills and their docs: `ask-matt`, `code-review`, `codebase-design`, `diagnosing-bugs`, `implement`, `implement-spec`, `improve-codebase-architecture`, `pr`, `tdd`, `to-spec`, `setup-matt-pocock-skills`.
- Move the nine general methodology skills into `skills/productivity/` with their docs pages, updating their references to `/setup-modeling-skills` and the modeling flows.
- Fold the predecessor setup skill's tracker/triage/domain config duties into `setup-modeling-skills` via seed templates under `skills/modeling/setup-modeling-skills/templates/`.
- Promoted buckets are now `skills/modeling/` (16) and `skills/productivity/` (16); `engineering/` is removed. Update `plugin.json`, READMEs, AGENTS.md, and cross-links.
- Keep the MIT license and attribution for retained Matt Pocock skills and repo tooling.

## Consequences

- The plugin lists 32 skills; coding work is outside this repo's scope.
- `ask-3d` routes only modeling flows; general skills are listed as productive standalone/vocabulary support.
- New repos initialize tracker, triage, domain, and modeling config all through `/setup-modeling-skills`.
