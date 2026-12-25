# 0001. Mirror the mattpocock/skills repository layout

## Status

Accepted; the `engineering/` bucket is superseded by [ADR-0002](./0002-prune-coding-skills-and-promote-general-skills.md).

## Context

This repo builds a suite of 3D-modeling agent skills, using `mattpocock/skills` as the reference for both authoring discipline and repository organisation. The first import put 27 skill folders flat at the repository root. That layout has no place for buckets, docs, promotion metadata, or the modeling skills to come.

## Decision

Mirror the upstream layout:

- Skills live under `skills/<bucket>/<skill-name>/`.
- Promoted buckets: `engineering/` (reference engineering skills) and `productivity/` (general workflow tools). New modeling skills live in `skills/modeling/` and are promoted there.
- Non-promoted buckets: `misc/`, `in-progress/`, `deprecated/`.
- Each promoted skill has an entry in `README.md`, `.claude-plugin/plugin.json`, and a docs page under `docs/<bucket>/<skill-name>.md`.
- Repo-level guidance lives in `.agents/`, validation tooling in `scripts/`, bucket summaries in `skills/<bucket>/README.md`.

## Consequences

- Every skill path changes; installers and local links must target `skills/<bucket>/<skill-name>`.
- Adding or renaming a promoted skill touches its folder, its bucket `README.md`, the top-level `README.md`, `.claude-plugin/plugin.json`, and its docs page.
- Frontmatter validation scans `skills/` recursively, so new buckets are checked automatically.
