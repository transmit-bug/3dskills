---
name: deliver-model
description: "Package a modeling handoff: artifacts, use notes, and limitations; add formal release evidence, read-back, and approvals when formal delivery is claimed."
disable-model-invocation: true
---

# Deliver Model

Package a modeling handoff at the depth the work's claim supports. The agent never claims more than the evidence proves and never self-approves an irreversible step or signs a safety/compliance release.

- **Informal handoff (default):** artifacts or source files, how to open/use/build them, and a short note of known limitations. No signed sheet, report, or review is required.
- **Formal release package:** when the work claims formal delivery (manufacturing or production release, safety/regulatory, signed handoff, or a one-way door), the full evidence package applies: signed or trial-authorized engineering sheet, passing report and renders, review, read-back, deviations, hashes, reproduce command, and named approvals.

## Preconditions

- Read the work's claim and acceptance. If the user asks for formal release, or the handoff is a production/manufacturing/safety/regulatory release or one-way door, use the formal release path.
- **Informal:** the artifact or source exists and can be described honestly; no modeling config, sheet, report, or review is required.
- **Formal:** a signed engineering sheet or an explicit trial authorization recorded with `pending human confirmation`; a passing `build-verify` report (`status: pass`) with renders and truth artifacts; a `model-review` report; and the modeling config and reference locations.

## Process

### Informal handoff

1. **Collect the artifact and notes.** Reference the artifact or source in place; include the build/use command, tool version when relevant, what the consumer needs to open or use it, and known limitations, simplifications, or open questions. Add hashes when useful for identity.
2. **Read back only what you claim.** If you claim an export opens or is usable in a specific format, run an available read-back and state whether it was geometric or structural/metadata-only. Otherwise list the limitation plainly; never claim unperformed read-back as proof.
3. **Write a short handoff note** at the user's requested location (or in the conversation), or hand off the artifact directly. Report the paths and limitations to the user.

### Formal release package

1. **Check evidence completeness.** Confirm the report says `pass`, every check has a `threshold_source` and `method`, failures/waivers are none, renders exist, the report matches the sheet's current revision/hash when recorded, and open questions are resolved or explicitly listed as accepted-for-trial in the delivery note. Check staged verification rows whose trigger covers the delivery stage: each must be run with evidence, explicitly waived/accepted, or excluded before formal release.
   **Evidence gaps block packaging**: a missing render/artifact/threshold source, a stale report older than the sheet revision, a failing check, or an undeclared deviation. Stop and report those instead of packaging. **Pending approvals** are different: missing formal human sign-off under recorded trial authorization, or a one-way door without approval, ships the package marked **pending** rather than stopping.
2. **Read back the deliverables.** Use the kernel skill's inspect/read-back command on every exported artifact. Verify units, scale, orientation/coordinate frame, part names, units of measure, solid/mesh validity, and file readability. State whether read-back is geometric or structural/metadata-only; a structural-only read-back is a limitation, not proof. If the kernel supports only structural/metadata read-back, use it and record the limitation; if no read-back is possible, mark delivery blocked/pending and say why. Rebuild from the documented command and compare source/artifact hashes or measured values.
3. **Assemble the package.** Reference artifacts in place with their hashes; put notes, read-back outputs, and the delivery note in the tracker feature directory (or the user's requested location). Collect:
   - truth artifact(s) and file hashes;
   - renders (profile-required views), `report.json`, and limitations;
   - signed engineering sheet with revision history (or trial authorization record);
   - reference index and cited sources;
   - drawing, BOM, annotations, and export settings required by the artifact profile/process;
   - deviations, waivers, accepted-for-trial open questions, and reproduce command;
   - tool/kernel versions, source hash, sheet hash/revision, and artifact hashes.
   Every deliverable required by the declared profile/process must exist; a missing profile deliverable is a gap that blocks formal delivery (list it explicitly and package only as pending/trial if approvals are otherwise the only open item).
4. **Write the delivery note** in the tracker's feature directory (`delivery.md` for the local markdown tracker) or the user's requested location:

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

5. **Gate the one-way doors.** For irreversible steps (tooling, purchase, production release, certifications) record explicit named human approval; if missing, deliver the package as **pending approval** and state what is blocked. Safety, regulatory, or compliance release requires a qualified human; the agent never signs it. A trial/internal package is **two-way**; production/manufacturing release is **one-way** and stays blocked until named approval.

## Done when

- **Informal:** artifact paths and use notes are handed off with honest limitations; any claimed format usability has read-back evidence or an explicit unverified limitation; no formal release claim is made.
- **Formal:** the report is `pass`, artifacts and renders exist, and the package contains every deliverable required by the artifact profile and process (or missing profile deliverables are listed as blocking gaps); every exported artifact has been read back or its limitation/blocker is recorded; deviations, waivers, open questions/accepted-for-trial items, hashes, tool versions, sheet revision/hash, and reproduce command are in the delivery note; staged checks triggered by delivery are run, waived, or excluded; one-way-door and safety-critical approvals are recorded by a named human or the package is explicitly marked pending/blocked with the reason; the delivery note path and artifact paths are reported to the user.
