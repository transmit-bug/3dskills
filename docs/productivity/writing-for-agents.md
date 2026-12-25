## What it does

`writing-for-agents` is the reference and audit standard for any document an agent consumes: a skill, an `AGENTS.md` / `CLAUDE.md`, a docs page reached by a pointer. It covers context pointers, the two loads (context and cognitive load), the information hierarchy, progressive disclosure, completion criteria, splitting, leading words, negation, and pruning.

Its defining constraint: the agent takes the same **process** every run rather than producing the same output. Every rule here changes the document's predictableness, not its prose style. The companion `SKILL-MECHANICS.md` covers skill frontmatter, invocation choice (model- vs user-invoked), and router skills.

## When to reach for it

Type `/writing-for-agents`, or the agent reaches for it automatically when creating or editing skills, `AGENTS.md` / `CLAUDE.md`, or any document reached through a pointer. Use it as a pass over a finished document, not as an introduction to writing.

## What it checks

- **Pointers**: front-loaded leading word, one trigger per branch, no identity the body repeats; must-have material behind a weak pointer is a variance bug.
- **Hierarchy**: steps are primary; reference pushed behind pointers when only some branches need it; concepts co-located; sprawl trimmed.
- **Steps**: every step has a checkable, exhaustive completion criterion; demand drives legwork.
- **Words**: leading words replace restatements; steer positively; a prohibition is a hard guardrail paired with its positive target; delete no-ops whole sentences.
- **Pruning**: one source of truth; environment is a source of truth (cache only expensive lookups); check relevance; sediment accumulates otherwise.

## It's working if

- A pointer's wording reliably triggers the reach for each real branch.
- Steps end on clear, demanding done bounds; reference used by one branch is disclosed.
- The same meaning lives in one place, and no sentence is a no-op.

## Where it fits

`writing-for-agents` is a model-invoked reference over the whole set, not a step in a flow. Every skill and docs page in this repo was written with it; [retro](./retro.md) can load it when proposing durable changes. The [productivity README](../../skills/productivity/README.md) lists the rest.
