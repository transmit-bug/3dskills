## What it does

`diagnosing-model` is a six-phase discipline for hard modeling failures: invalid/non-manifold solids, rebuild or boolean/constraint failures, interference, print failures, dimensional deviations, and export read-back failures. It builds a tight red-capable loop, reproduces and minimises, ranks falsifiable hypotheses, probes one variable at a time, fixes with a regression check, and cleans up.

Its defining constraint: no red-capable loop, no hypotheses. Reading the model to form a theory before one command goes red on the symptom is the exact failure it blocks.

## When to reach for it

Type `/diagnosing-model`, or the agent reaches for it automatically on "debug/diagnose the model", a failing verifier check, or a broken print/fit/rebuild. It is slow and thorough on purpose; it is the wrong tool for a quick nominal question.

| Situation | Where to go |
| --- | --- |
| One known failure with a symptom | This skill |
| Routine build/fix loop on a planned slice | [build-verify](./build-verify.md) |
| Need evidence read-back or delivery packaging | [deliver-model](./deliver-model.md) |
| Requirements or design unclear, not yet failing | [engineering-sheet](./engineering-sheet.md) |

## The loop is the skill

A tight loop can be a seeded verifier fixture (using the `--model`/`--out-dir`/`--report` overrides), one kernel query, a minimal slice, a differential run, a read-back check, a section/measurement probe, a physical measurement loop, or a bisection harness. Fast, deterministic, sharp against the user's exact symptom, and agent-runnable.

When the fix changes a dimension, tolerance, interface, or verification threshold, it needs an engineering sheet revision with user approval. When the root cause is a kernel limitation or reference contradiction, it is recorded as a limitation/open question and fixed in the kernel skill or evidence register, not by hacking the model.

## It's working if

- You can see the command that already went red and the one-variable probe that confirmed the cause.
- The minimal repro and original scenario both go green after the fix.
- A permanent regression check or marked fixture exists, and temporary probes are gone.
- The root cause and evidence path are recorded.

## Where it fits

`diagnosing-model` is the on-ramp for failures inside the modeling flow. It feeds fixes back into [build-verify](./build-verify.md) and updates the [engineering sheet](./engineering-sheet.md) or reference register when the cause is upstream.
