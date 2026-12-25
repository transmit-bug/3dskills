## What it does

`domain-modeling` builds and sharpens a project's **domain model**: the shared vocabulary in `GLOSSARY.md`, hard-to-reverse decisions in `docs/adr/`, and the discipline for challenging fuzzy terms. It runs underneath other skills more often than on its own.

Its defining constraint: the glossary is vocabulary only — project terms with tight definitions and explicit `_Avoid_:` synonyms — never a spec, scratch pad, or implementation notes. An ADR records decisions that are hard to reverse, surprising without context, and the result of a real tradeoff.

## When to reach for it

Type `/domain-modeling`, or the agent reaches for it automatically when discussing project terminology, writing or editing a `GLOSSARY.md` or ADR, or when another skill needs domain-language vocabulary.

## The loop

**Challenge → scenario → record.** Challenge each term with boundary scenarios; separate the concept from its current implementation; name the avoided synonyms; record resolved terms in `GLOSSARY.md` lazily. When a load-bearing tradeoff is settled, offer an ADR in `docs/adr/` using the repo's ADR format. Read `docs/agents/domain.md` for the consumer rules skills follow.

## It's working if

- Every glossary term is defined in plain language, with avoided synonyms listed.
- Boundary scenarios expose vague or overloaded words instead of hiding them in prose.
- ADRs exist only for genuinely hard-to-reverse, surprising, tradeoff decisions; rejected alternatives are recorded.
- Output names concepts using glossary vocabulary rather than drifting to synonyms.

## Where it fits

`domain-modeling` is a **model-invoked reference** in the vocabulary layer. [grill-with-docs](./grill-with-docs.md), [wayfinder](./wayfinder.md), [triage](./triage.md), and [improve-model-architecture](../modeling/improve-model-architecture.md) drive it while working. It is the vocabulary source for [GLOSSARY.md](../../GLOSSARY.md) and [docs/agents/domain.md](../../docs/agents/domain.md). The [productivity README](../../skills/productivity/README.md) lists the rest.
