# Contributing

Every skill and change is judged against the bar in [`SCOPE.md`](./SCOPE.md). Read it first.

## Adding a modeling skill

A promoted skill in `skills/modeling/` is complete when:

- Its folder is `skills/modeling/<skill-name>/` with `SKILL.md`, `agents/openai.yaml`, and any sibling reference docs or `scripts/`.
- `SKILL.md` frontmatter has `name` equal to the folder name and a `description` matching its invocation mode (see [`.agents/invocation.md`](./.agents/invocation.md)).
- The skill states its deterministic verifier and the dual-track evidence required before claiming done, per the two iron laws in [AGENTS.md](./AGENTS.md).
- It has a row in `skills/modeling/README.md`, an entry in the top-level `README.md`, an entry in `.claude-plugin/plugin.json`'s `skills` array, and a docs page at `docs/modeling/<skill-name>.md` written per [`.agents/writing-docs.md`](./.agents/writing-docs.md).
- `skills/productivity/README.md` lists general workflow skills; `ask-3d` routes to modeling skills that belong to a user flow.
- `npm run check-frontmatter` passes.

Unfinished ideas go in `skills/in-progress/`, which is excluded from the plugin, top-level README, and docs pages.

## Issues

Issues are for tracking changes to the skills. A useful issue describes an observed failure in a real session: what you ran, what the skill did, what you expected. One problem per issue; short; repro steps first. No pasted full specs or rewritten `SKILL.md` files.

## Editing an existing skill

Read [AGENTS.md](./AGENTS.md) and the authoring standard in `skills/productivity/writing-for-agents/SKILL.md` before editing. Update the docs page when behaviour changes, and re-sync `ask-3d` (and the bucket READMEs) when a skill is added, renamed, removed, or moved in the flows.
