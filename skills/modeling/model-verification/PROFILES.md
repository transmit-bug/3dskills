# Artifact Profiles

An **artifact profile** names what kind of 3D output a formal verification or release claim covers and therefore which checks, evidence, and deliverable read-back are mandatory. It is recorded in `docs/agents/modeling.md` when formal verification is set up.

Profiles apply to formal verification and release claims; informal modeling does not need a profile. The base contract in `REPORT-FORMAT.md`, `CHECKS.md`, and `KERNEL-ADAPTER.md` applies when a profile is used, and a profile adds required checks and deliverable contracts on top. A workspace may combine profiles (for example a mechanical assembly whose housing is printed), but each formal deliverable must name its profile.

| Profile | Typical consumer | Required evidence beyond the base contract | Deliverable / read-back |
| --- | --- | --- | --- |
| `mechanical-part` | Machined/molded/printed single part, STEP exchange | dimensions/CTQs with provenance; tolerance stack and fits; process-profile DFM checks; mass properties; drawing if released | STEP (AP/units/frame) + drawing + report; geometric or structural read-back disclosed |
| `mechanical-assembly` | Multi-part mechanism or fixture | per-part checks + contact graph, interference = 0, clearances, motion envelope, tool access, assembly sequence, BOM, subassembly interface seams, stack-ups | assembly STEP/GLB + BOM + renders + report; motion/contact evidence |
| `additive-print` | FFF/SLA/SLS/metal printed part | watertight mesh, minimum wall, overhang/bridging, support/orientation, shrinkage/warp allowance, clearance allowance, drain/escape, build envelope, tolerance vs print capability | STL/3MF with units/orientation + print notes + report; mesh read-back |
| `sheet-metal` | Bent/cut sheet part | uniform thickness, bend radius, K-factor/bend allowance, relief cuts, hole-to-edge, flat pattern, finish | DXF/flat pattern + STEP + drawing + report |
| `injection-molded` | Molded part | draft, uniform wall, ribs/radii, gate/ejector, weld lines/sink, shrinkage/warp, tolerance vs capability; tooling one-way approval | part STEP + DFM report + drawing + tooling approval record |
| `dcc-scene` | Editable 3D scene/asset for rendering or animation | poly/topology budget, manifold/edge flow, UV/texel density, normals/tangents, LODs, rig/skin weights, animation range, collision meshes, PBR material/texture checks, reference render comparison, engine performance budget | scene source + exported asset + renders + report; re-import/read-back |
| `web-asset` | GLB/glTF/WebGL real-time asset | bounds/scale/orientation/axis convention, triangle/draw-call budget, texture/material budget, collision/LOD, glTF validation/read-back, performance/render evidence | GLB/glTF + metadata + renders + report; schema/read-back |

## Selecting a profile

- The consumer's required truth artifact decides the profile (STEP for machining, STL/3MF for printing, `.blend`/scene source for DCC, GLB/web for runtime).
- Record the profile in `docs/agents/modeling.md` together with the process/material context.
- The profile's required checks go into the engineering sheet's verification plan with thresholds and sources; the deliverable contract goes into the sheet's Truth Artifact and Deliverable section.
- Profile-specific limits the kernel cannot measure are recorded as `manual`/`unsupported` in the report and as open questions/limitations. Mandatory profile items that are not automated (BOM, assembly sequence/access, manual DFM checks) appear in the report with their true method and cited evidence, or are declared staged/out-of-scope in the sheet; they are never silently absent.

## Profiles are not kernel bindings

A profile names artifact kinds and required evidence, never a specific engine's CLI. Kernel commands come from the kernel's own skill; a profile can be satisfied by any kernel adapter that supplies the required capability table.
