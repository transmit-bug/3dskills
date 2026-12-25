# The canonical install block

One install story, one wording. `README.md` and every page under `docs/` use this wording.

## Local development

Link every promoted and in-progress skill into the local harness skill directories (`~/.claude/skills`, `~/.agents/skills`):

```bash
scripts/link-skills.sh
```

Each entry is a symlink into this repo, so a `git pull` keeps installed skills current. Re-run after adding, removing, or renaming a skill.

## Shared install

When this repo is published, install from the repository URL:

```bash
npx skills@latest add <owner>/3dskills -a <agent>
```

Updates are manual: run `npx skills@latest update`, then re-run `add` to pick up new skills.
