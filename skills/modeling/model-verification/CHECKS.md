# Checks Catalog

This catalog applies when a formal verifier checks an engineering sheet. Pick checks that prove the sheet's requirements; every check needs a threshold with a source (sheet line or indexed reference entry). Prefer kernel-native measurements over estimates. Informal work can use existing commands, renders, scripts, or human acceptance without mapping to these kinds.

| Kind | What it proves | Typical measurement | Threshold source |
| --- | --- | --- | --- |
| `geometry.validity` | Solid is buildable and closed | watertight, boundary edges, non-manifold edges, degenerate faces, consistent winding | sheet verification plan |
| `geometry.dimension` | Envelope and key sizes match the sheet | bounding box, size, position, axis distance | sheet dimension row |
| `fit.clearance` | Mating and moving parts clear or touch as designed | minimum distance between part pairs; contact type | indexed clearance reference or sheet |
| `assembly.interference` | No unintended solid overlap | intersection findings = 0 | sheet verification plan |
| `assembly.contact` | Required fits and mates are present | expected contact pairs / flush contacts | sheet interfaces/mates |
| `function.ratio` | Functional relation holds | center distance, gear ratio, stroke, travel | sheet requirements |
| `assembly.motion` | Moving parts stay clear and travel within limits | swept collision/interference, travel envelope, DOF/range, stop positions | sheet interfaces/motion rows |
| `assembly.access` | Assembly and tooling are possible | tool/fastener access, insertion/assembly sequence, wrench clearance | sheet interfaces/process constraints |
| `process.dfm` | Geometry fits the chosen process | draft, tool radius/reach, wall, overhang/bridge, bend radius, gate/ejector, stock/envelope, finish | process profile + indexed reference |
| `deliverable.bom` | BOM is complete and consistent | part names/numbers, quantities, standard parts/alternates, material/finish, revision | sheet deliverable contract |
| `deliverable.drawing` | Drawing matches the model and release needs | views/projection, units, dimensions/GD&T, datum scheme, title block, revision | sheet deliverable contract |
| `manufacturing.wall` | Wall thickness is manufacturable | minimum wall thickness with location | indexed reference or sheet |
| `manufacturing.overhang` | Printability / tool access | overhang angle, unsupported span, axis access | indexed reference or sheet |
| `manufacturing.envelope` | Fits the process envelope | bounding box vs build volume | indexed reference or sheet |
| `evidence.render` | Visual track exists and is current | render files for configured views | sheet verification plan |
| `evidence.artifact` | Truth artifact exists and rebuilds | export exists, read-back succeeds, clean rebuild matches | sheet truth artifact |

## Thresholds and red fixtures

- Set thresholds before building. A threshold lowered after a failure must appear as an engineering sheet revision with the user's approval.
- When a reference gives only a measured baseline and no minimum, follow the threshold-derivation rule in [ENGINEERING-SHEET-FORMAT.md](../engineering-sheet/ENGINEERING-SHEET-FORMAT.md); never silently pick a number.
- For each high-risk check, know what a red fixture looks like: an undersized wall, a shaft extension that consumes a safety gap, a hidden fastener head intersecting a rotating part, a wrong phase. Run the verifier against the fixture once to prove the check can fail.
- Mesh and faceted kernels change measured values: size tolerances to the kernel's actual read-back precision, and record the allowance in the modeling config.
- Every mating, moving, or nearby critical pair in the sheet either gets a fit/clearance check or an explicit exclusion/open question; a reference budget that omits a pair is a coverage gap to record.
- Each verification-plan row and report check declares its `method` using the classes owned by [REPORT-FORMAT.md](./REPORT-FORMAT.md). Capability-table values map as native -> `kernel`, derivable -> `derived`, manual -> `manual`, unsupported -> open question or exclusion.

## Kernel capabilities

Check capability comes from the kernel adapter's capability table (`KERNEL-ADAPTER.md`), filled from the kernel's own skill:

- `native`: the kernel exposes a direct query; map it into a report check.
- `derivable`: compute from structured kernel output and record the formula.
- `manual`: the kernel cannot measure it; record a concrete observation with its evidence and state it is manual.
- `unsupported`: record an open question or out-of-scope entry in the sheet; never claim a kernel pass.

Tool-specific commands, output fields, and known quirks belong in the kernel's own skill and the project adapter notes, not in this catalog.
