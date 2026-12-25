# Design Brief Format

The default, non-blocking commitment record. It is not signed and does not block a build; use it when intent, key parameters, or acceptance need to persist. It may stay in the conversation when persistence is not needed.

```markdown
# Design Brief: <name>

Date: <YYYY-MM-DD>

## Intent

<what this is for, who consumes it, and the declared acceptance: script pass / visual review / human accepted / explanation check>

## Sources

<existing paths/URLs; reference index if any; "none" with reason>

## Key Parameters and Decisions

| Item | Value | Source / basis | Open? |
| --- | --- | --- | --- |

## Open Questions

- <question and owner; or none>

## Simplifications and Notes

<deliberate reductions, known limits, next step>
```

For a work item that needs formal acceptance, replace this brief with the full engineering sheet in [ENGINEERING-SHEET-FORMAT.md](./ENGINEERING-SHEET-FORMAT.md).
