## What it does

`teach` teaches the user a skill or concept inside the workspace, adapting to their level and checking understanding with exercises rather than a monologue. Lessons and exercises are recorded in a workspace directory so learning persists across sessions.

Its defining constraint: it teaches **this** user in **this** workspace; it probes prior knowledge, builds small steps, asks the user to apply the idea, and adjusts from the answers.

## When to reach for it

You invoke this by typing `/teach`, and the agent won't reach for it on its own. Reach for it when being grilled about something you do not understand, learning a new topic, or onboarding onto a project's tools and vocabulary.

| Situation | Where to go |
| --- | --- |
| Need cited facts, not lessons | [research](./research.md) |
| Pause the work and learn elsewhere | [handoff](./handoff.md) into a teaching workspace |
| Need a concept defined precisely | [domain-modeling](./domain-modeling.md) |

## How it works

It grounds lessons in the workspace when relevant, keeps a learning record (what was covered, exercises and answers), asks check questions as it goes, and adjusts pace from errors. It does not silently finish the user's exercise for them.

## It's working if

- Each lesson states a concrete goal, checks understanding, and gives a small application.
- The learning record shows what was covered and what remains shaky.
- The user can redo an exercise later and see their prior results.

## Where it fits

`teach` is a reach-for-it-anytime standalone, paired with [handoff](./handoff.md) for pausing real work to learn. Its sibling is [research](./research.md) for cited documents instead of lessons. The [productivity README](../../skills/productivity/README.md) lists the rest.
