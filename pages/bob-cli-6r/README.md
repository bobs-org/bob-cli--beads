# Bead: bob-cli-6r — bob task reconcile silently deletes non-task lines between tasks inside a generated status group

[Bead Pages](../README.md) / bob-cli-6r

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.6w` · **Size:** small
**Created:** 2026-10-12 06:05:05 EDT · **Closed:** 2026-10-12 06:49:57 EDT

## Description

\## Bug

- **Location:** `src/native/task_status_groups/parse.rs::split_group_prose + emit.rs::emit_group`

Root cause: `split_group_prose` (src/native/task_status_groups/parse.rs) keeps only the
`DirectPiece::Other` runs *before the first* and *after the last* task of a marked group;
`grouping_plan`/`emit_group` (emit.rs) then rebuild the group from `leading + tasks + trailing`,
so any non-whitespace Other piece *between* two tasks is silently discarded. Nothing is warned.

Repro (temporary unit test through `transform` with the standard `#task` classification;
reproduced on master a55a22e, 2026-10-12):

1. Plain bullet between done tasks, nothing else changes:
   input `### Done & Canceled` + `<!-- bob:task-status-group:v1:closed -->` + blank +
   `- [x] #task a` / `- remember to email Alice` / `- [x] #task b`
   -> output keeps both tasks, deletes `- remember to email Alice`, `changed=true`, `warnings=[]`.
2. Prose between tasks: `Leading prose.` / `- [*] #task a` / blank / `Middle prose.` / blank /
   `- [/] #task b` / blank / `Trailing prose.` in a marked Next & In Progress group
   -> `Middle prose.` is deleted; leading and trailing prose survive.
3. A stray `<!-- bob:task-status-group:v1:blocked -->` left between tasks after a heading was
   deleted is dropped the same way, so the documented `malformed_ownership` guard never fires
   for markers inside a group body.

Live vault exposure today: 0 of 264 managed groups contain non-task root content, so no
known loss yet, but `bob task reconcile` runs unattended every 15 minutes.


Silent data loss of user-authored lines in any area/project note whose generated status
group holds a non-task line between two tasks (a jotted plain bullet, prose, a comment).
It contradicts the original design (plan:202609/task_status_groups.md: "Valid plain prose
inside an established managed group stays with that group"). Either preserve interior
pieces or fail closed (ownership_collision) when a group body holds non-whitespace content
between tasks. The marker-free status-group design in
research:202610/task_status_group_markers.md removes the bug by construction, because group
bodies may then hold only tasks and blank lines.

## Notes

[2026-10-12T10:14:07Z · 6w] Correction: the research report referenced in the impact field lives at research:202610/task_status_group_markers/task_status_group_markers.md (snapshot file:explicit:95e24b128c02b69bff12f95d), not research:202610/task_status_group_markers.md. Its section 3 has the repro and section 5 the marker-free design that removes this bug by construction; if that design lands first, close this bead as superseded.

[2026-10-12T10:14:58Z · 6w] Final report snapshot is file:explicit:1e88a6b4172deef6e51b7001 (supersedes file:explicit:95e24b128c02b69bff12f95d, which only differs in figure links).

[2026-10-12T10:49:57Z · 6w.w0--code] Marker-free title-and-shape ownership fails closed on non-task group content; covered by interior_content_in_groups_fails_closed (plain bullet, prose, HTML comment, and legacy marker between tasks plus leading/trailing prose, marker-free and legacy)

## References

- file:explicit:95e24b128c02b69bff12f95d
- file:explicit:1e88a6b4172deef6e51b7001

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6r: bob task reconcile silently deletes non-task lines between tasks inside a generated status group [closed]"]
```
