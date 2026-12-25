# Model-invoked vs user-invoked

Every `SKILL.md` in this repo is a skill. The one axis that splits them is **invocation**: who can reach it.

- **User-invoked**: reachable only by the human typing its name. Set `disable-model-invocation: true` in the frontmatter and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. The `description` is human-facing: a one-line summary with trigger lists stripped.
- **Model-invoked**: reachable by model or user. Omit `disable-model-invocation` and the `policy` block from `agents/openai.yaml`. The `description` is model-facing and keeps trigger branches ("Use when the user wants..., mentions..., asks for...").

A user-invoked skill may call model-invoked skills, and never another user-invoked skill. Keep `agents/openai.yaml` in sync with the frontmatter: a skill is user-invoked in both harnesses or neither.

Skills compose by instructing the agent to **call the Skill tool with the skill name** (`Call the Skill tool with "grilling"`). Say the tool name; a bare `/skill` mention is left for the model to interpret. One skill per call, so two skills means two calls. When a precondition is a user-invoked skill, phrase it for the human: "tell the user to run `/setup-...`".

Merely reading `GLOSSARY.md` for vocabulary is a one-line prose pointer, not the `domain-modeling` skill. Only the active build/sharpen discipline is `domain-modeling`.
