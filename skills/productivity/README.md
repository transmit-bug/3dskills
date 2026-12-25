# Productivity

General workflow and methodology skills, not specific to any modeling engine. They support the modeling flows and work standalone.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[grill-me](./grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[grill-with-docs](./grill-with-docs/SKILL.md)**: The same interview, recording settled terms in `GLOSSARY.md` and decisions as ADRs.
- **[handoff](./handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./teach/SKILL.md)**: Teach the user a new skill or concept, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for someone else.
- **[wait-what](./wait-what/SKILL.md)**: Fire when a message does not land; the agent re-pitches it in plain language using the glossary.
- **[retro](./retro/SKILL.md)**: Turn friction from a hard session into durable checks, rules, or templates.
- **[to-tickets](./to-tickets/SKILL.md)**: Slice a settled plan or engineering sheet into vertical tracer-bullet tickets with blocking edges.
- **[triage](./triage/SKILL.md)**: Move issues and external PRs through triage roles, verify them, and brief them.
- **[wayfinder](./wayfinder/SKILL.md)**: Plan an effort bigger than one session as a map of decision tickets.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[grilling](./grilling/SKILL.md)**: The interview primitive: interrogate a plan one question at a time until understanding is shared.
- **[writing-for-agents](./writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.
- **[domain-modeling](./domain-modeling/SKILL.md)**: Sharpen the project's domain language in `GLOSSARY.md` and record hard-to-reverse decisions as ADRs.
- **[research](./research/SKILL.md)**: Investigate a question against high-trust primary sources and capture cited findings in a Markdown file.
- **[prototype](./prototype/SKILL.md)**: Build a throwaway prototype to answer a design question, then capture it as a primary source.
- **[wizard](./wizard/SKILL.md)**: Generate an interactive bash wizard that walks a human through steps only they can perform.
