# Report Format

Every formal verifier writes one JSON report. The report is the numeric track of formal dual-track evidence; renders are the visual track. Both are required for formal PASS. Informal modeling work does not need a report unless it claims formal verification.

## Shape

```json
{
  "schema_version": "1.0",
  "status": "pass",
  "artifact": {
    "path": "output/part.step",
    "kind": "step",
    "source": "model/part.<ext>"
  },
  "units": "mm",
  "sheet": {
    "path": ".scratch/feature/engineering-sheet.md",
    "revision": "1",
    "sha256": "<hash>"
  },
  "tool": {
    "name": "<kernel>",
    "version": "<version>",
    "command": "<verifier invocation>"
  },
  "checks": [
    {
      "id": "V-01",
      "kind": "geometry.validity",
      "method": "kernel",
      "threshold": "all parts watertight, boundary_edges=0, non_manifold_edges=0",
      "threshold_source": "sheet: V-01",
      "actual": "8/8 parts watertight",
      "location": null,
      "pass": true,
      "message": "all parts watertight"
    }
  ],
  "metrics": {
    "bounding_box": { "min": [-30, -16, 0], "max": [90, 16, 80] },
    "volume": 154929.473,
    "parts": {
      "housing": { "watertight": true, "volume": 154929.473, "size": [120, 32, 76] }
    }
  },
  "renders": [
    { "view": "quad", "path": "output/renders/quad.png" }
  ],
  "limitations": [
    {
      "kind": "read_back",
      "detail": "exported STEP read back structurally (solid count, units, header) only; no independent geometric read-back available",
      "affected_checks": ["V-14"]
    }
  ],
  "reproduce_command": "./verify-model.sh",
  "timestamp": "2026-12-25T12:00:00Z"
}
```

## Rules

- `status` is `pass` only when every check has `pass: true`, the artifact exists, and at least one render exists. Otherwise `fail`.
- `checks` is the verdict. Each check has a stable `id` matching the engineering sheet's verification plan, a `kind` from the catalog, `threshold`, `threshold_source` (`sheet: <row id>`, an indexed reference path `<path>[#location]` such as `knowledge/...`, `ref/...`, or a URL, or `provisional: setup` before the sheet exists), `actual`, `method`, and a `pass` flag. Optional `evidence` lists file paths backing manual/analytic/simulation/prototype/inspection checks.
- `sheet` records the engineering-sheet path, revision, and sha256 the verifier ran against when a sheet exists. A report whose sheet revision/hash differs from the current sheet is stale and blocks delivery until rerun.
- `method` is one of `kernel` (native kernel query), `derived` (computed from structured kernel output or source/sheet inputs), `analytic` (closed-form or standard calculation), `simulation` (FEA/CFD/thermal/etc.), `prototype` (physical test), `inspection` (measurement/metrology), or `manual` (recorded human observation). Put calculation details in `message`; never label a derived or manual check as `kernel`. Match the method to how the actual value was obtained: a value parsed from source text is `derived`, not `manual` or `kernel`.
- Every mandatory verification row in the sheet appears in the report. Non-automated checks (`manual`, `analytic`, `simulation`, `prototype`, `inspection`) pass only when an observation or evidence record is cited in an optional `evidence` list of paths (or in `message`); a check not yet performed, or whose threshold/capability is still open, stays `pass: false` with a pending message, or is declared staged in the sheet—never silently omitted. A `manual` check names the observer and whether it is human observation or agent desk review; human confirmation pending stays non-passing or staged.
- Checks declared in the sheet's `Staged Verification` section are listed in `limitations` (`kind: staged`, `affected_checks`) and excluded from `checks`; they do not block current-stage `status`, but they block the stage where they are required. Requirements in `Out of Scope` are not report checks.
- `location` carries world coordinates for failures the reader must find (collision point, thin wall point, wrong feature); when the kernel provides only a part pair, record the pair in the message and state the location method. Use `null` for whole-part or whole-assembly checks.
- Messages are written for a model: name the check, expected vs actual, location, and what to change. No stack traces as the only message.
- `threshold_source` must resolve. A threshold with no sheet or reference source is a finding; record it as an open question rather than a silent number.
- Missing metrics are `null` with a reason in the corresponding check message; never omit a metric silently or invent a value.
- `limitations` is always present (may be empty). Every kernel/adapter limitation that affects a check is recorded as `{kind, detail, affected_checks}`: read-back mode (`read_back`: structural-only vs geometric), missing failure coordinates (pair-only), output precision/rounding, unavailable capability, unit/scaling quirks. State whether an exported artifact was read back geometrically or only structurally; structural read-back does not prove the geometry survived export.
- Renders are paths relative to the workspace root; each render entry names its `view`.
- `reproduce_command` re-runs build plus verification from the workspace root.
- `timestamp` is ISO 8601 UTC.

## Verifier CLI convention

The project verifier and build commands follow a small override contract so sheet checks can be exercised against fixtures without touching green evidence:

- With no arguments they use the paths from `docs/agents/modeling.md`.
- `--model <source>` selects an alternate modeling source.
- `--out-dir <dir>` redirects the artifact root; renders default to `<out-dir>/renders/` and the artifact path is declared relative to `<out-dir>` in `docs/agents/modeling.md` (default `<out-dir>/<artifact-name>`).
- `--report <path>` redirects the report (default `<out-dir>/report.json`).

Equivalent environment variables or flags are acceptable if documented in `docs/agents/modeling.md`. Resolve defaults and override paths relative to the workspace root (the verifier changes to the workspace root before resolving); if a project resolves them differently, document it in `docs/agents/modeling.md`. The exit code is `0` only on `status: pass`.

## Exit code

The verifier process exits `0` when `status` is `pass`, nonzero otherwise, and prints the report path and the failing check ids on failure.
