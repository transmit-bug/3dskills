## What it does

`wizard` generates an interactive bash wizard that walks a human through steps only they can perform: browser approvals, credentials/secrets, third-party dashboards, purchases, account provisioning, or one-off cutovers. It handles prompts, validation, retries, hidden secret entry, idempotent `.env` updates, and a closing summary.

Its defining constraint: the wizard runs on the human's machine and stops at human-only steps; it never bakes in guesses for unknown facts or pretends to perform vendor actions. Steps that need the user's password, 2FA, click, or judgement belong here, not in the agent's tool loop.

## When to reach for it

Type `/wizard`, or the agent reaches for it automatically when a procedure requires human-only actions, credentials, external dashboards, or a repeatable setup path for someone else.

| Situation | Where to go |
| --- | --- |
| Agent can perform the setup itself | [setup-modeling-skills](../modeling/setup-modeling-skills.md) |
| Deciding what to build | [grill-with-docs](./grill-with-docs.md) -> [engineering-sheet](../modeling/engineering-sheet.md) |
| Human-only clicks, keys, or vendor setup | `/wizard` |

## How it works

It scopes the procedure and prerequisites (missing keys, accounts, tools), then authors a self-contained bash script from the bundled template: staged progress, confirmation gates, URL opening (including WSL), masked secret input, idempotent env/config upserts, and a summary of skipped steps. The fixed library above the `STAGES` marker is never hand-edited.

## It's working if

- Running the script walks a human from start to finish without the agent holding secrets.
- Re-running is idempotent and skipped steps are reported.
- No unknown credentials/values are hardcoded; secrets are prompted or read from the environment.

## Where it fits

`wizard` is a standalone at the line where automation stops and a human must act. It pairs with [setup-modeling-skills](../modeling/setup-modeling-skills.md) (agent-side setup) and [deliver-model](../modeling/deliver-model.md) (handoff steps). The [productivity README](../../skills/productivity/README.md) lists the rest.
