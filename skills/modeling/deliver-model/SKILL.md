---
name: deliver-model
description: "Package a verified modeling build for handoff: artifacts, renders, report, sheet, deviations, read-back, reproduce command, and approvals."
disable-model-invocation: true
---

# Deliver Model

The delivery gate turns a verified build into a handoff package. It confirms the evidence is complete, reads back the exported deliverables, records deviations and open questions, and gates **one-way doors** on human approval.

## Preconditions

- A signed engineering sheet, or an explicit trial authorization recorded with `pending human confirmation`. A pending sign-off under recorded trial authorization is an allowed pending state, not a completeness gap.
- A passing `build-verify` report (`status: pass`) with renders and truth artifacts.
- A `model-review` report (canonical feature record: `.scratch/<feature-slug>/model-review.md` under the local tracker, or the tracker location you used), or an explicit note that review was skipped.
- Modeling config and reference directory exist; if not, tell the user to run `/setup-modeling-skills`.

## Process

1. **Check evidence completeness.** Confirm the report says `pass`, every check has a `threshold_source` and `method`, failures/waivers are none, renders exist, the report matches the sheet's current revision/hash (when the report records it), and open questions are either resolved or explicitly listed as accepted-for-trial in the delivery note.

   **Evidence gaps block packaging**: a missing render/artifact/threshold source, a stale report older than the sheet revision, a failing check, or an undeclared deviation. Stop and report those instead of packaging. **Pending approvals** are different: missing formal human sign-off under recorded trial authorization, or a one-way door without approval, ships the package marked **pending** rather than stopping.

2. **Read back the deliverables.** Use the kernel skill's inspect/read-back command on every exported artifact. Verify units, scale, orientation/coordinate frame, part names, units of measure, solid/mesh validity, and file readability. State whether read-back is geometric or structural/metadata-only; a structural-only read-back is a limitation, not proof. If the kernel supports only structural/metadata read-back for a format, use that and record the limitation; if no read-back is possible at all, mark delivery **blocked/pending** and say why. Rebuild from the documented command and compare source/artifact hashes or measured values.
3. **Assemble the package.** Reference artifacts in place with their hashes; put notes, read-back outputs, and the delivery note in the tracker feature directory (or the user's requested location). Collect:
   - truth artifact(s) and their file hashes;
   - renders (profile-required views), `report.json`, and limitations;
   - signed engineering sheet with revision history (or trial authorization record);
   - reference index and cited `ref/` sources;
   - drawing, BOM, annotations, and export settings required by the artifact profile/process;
   - deviations, waivers, accepted-for-trial open questions, and reproduce command;
   - tool/kernel versions, source hash, sheet hash/revision, and artifact hashes.

   Every deliverable required by the declared profile/process must exist; a missing profile deliverable is a gap that blocks formal delivery (list it explicitly and package only as pending/trial if approvals are otherwise the only open item).
4. **Write the delivery note.** Use the template below in the tracker's feature directory (`delivery.md` for the local markdown tracker) or the user's requested location.

```markdown
# Delivery: <feature or artifact name>

Status: <trial package, pending human approval | approved | blocked>

## Summary

<smallest view that makes the result clear: artifact tree, rendered view, key dimensions; include the artifact profile and BOM when the profile requires them>

## Evidence

- **Report:** <path> — status, check counts, sheet revision/hash, method breakdown
- **Renders:** <paths>
- **Before/after:** <only when fixing a failed check or revising an earlier build; otherwise N/A>
- **Read-back:** <geometric | structural-only, commands, findings, limitations>

## Deviations and Open Questions

- <sheet row/check id> — <deviation, waiver, unresolved question, or accepted-for-trial; approver if waived>

## Reproduce and Hashes

- Command: `<rebuild + verify + read-back commands>`
- Tool versions: `<kernel/adapter versions>`
- Hashes: `<source, config, sheet, report, truth artifacts, renders (sha256)>`

## Risk and Door

**Door:** <two-way for trial/internal; one-way for tooling, purchase, production release, certification>
**Blast radius:** <who/what is affected>
**Approval:** <named human approval for one-way doors or safety-critical release; pending if not yet given; never self-signed>
```

5. **Gate the one-way doors.** For irreversible steps (tooling, purchase, production release, certifications) the kernel/sheet/process must record explicit named human approval; if it is missing, deliver the package as **pending approval** and state what is blocked. Safety, regulatory, or compliance release requires a qualified human; the agent never signs it. A trial/internal package is **two-way**; production/manufacturing release is **one-way** and stays blocked until named approval.

## Done when

- The report is `pass`, artifacts and renders exist, and the package contains every deliverable required by the artifact profile and process (or missing profile deliverables are listed as blocking gaps).
- Every exported artifact has been read back, or its read-back limitation or blocker is recorded.
- Deviations, waivers, open questions/accepted-for-trial items, hashes, tool versions, sheet revision/hash, and the reproduce command are in the delivery note.
- One-way-door and safety-critical approvals are recorded by a named human, or the package is explicitly marked pending approval/blocked with the reason.
- The delivery note path and artifact paths are reported to the user.
