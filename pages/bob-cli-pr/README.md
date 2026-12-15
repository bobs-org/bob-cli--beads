# Bead: bob-cli-pr — Requirement close Undo refuses after project frontmatter refresh

[Bead Pages](../README.md) / bob-cli-pr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1fn--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1fn.md) · **Size:** large
**Created:** 2026-11-23 13:39:54 EST · **Closed:** 2026-11-27 10:08:47 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-pi][1] | Both involve Bob Project Tasks' processFrontMatter count refresh; this task tracks the separate Undo postimage refusal after a requirement Carry. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pi/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `plugins/task-status-cycler/src/713a-nav-req-close-receipt.js` (guarded requirement Undo)

After a Carry or Carry+pull-in in a project note, Bob Project Tasks refreshes `task_count` / `open_task_count` frontmatter after autosave. The receipt's guarded Undo compares the whole note and refuses with `Could not undo requirement writes`, even though only frontmatter changed.

Reproduction: close a project task with Pending requirements, choose Carry, wait for the project count frontmatter refresh, then click Undo.

The requirement writes remain in the note and require manual cleanup. Investigate a guarded Undo that survives unrelated frontmatter changes while preserving protection against edits to the requirement and carried-task writes.

---

\## Bug

- **Location:** `plugins/task-status-cycler/src/713a-nav-req-close-receipt.js`

Close a project task with Pending requirements and choose Carry or Carry+pull-in. Wait for Bob Project Tasks to refresh task_count/open_task_count after autosave, then click the receipt’s Undo; it refuses with “Could not undo requirement writes” even though only frontmatter changed.

Requirement writes remain after a user requests Undo, requiring manual cleanup.

## Notes

[2026-11-27T15:08:47Z · 1h4] Triage 2026-11-27: bob-plugins b4023b85 removed the Bob Project Tasks count refresh the day after this bead was filed. No other processFrontMatter writer remains (211 only carries a comment banning it).

## References

- [plan:202611/req\_close\_note\_drift.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/req_close_note_drift.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pr: Requirement close Undo refuses after project frontmatter refresh [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fn--code][1] | Verify the follow-up bead is linked, described, and ready for triage | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1fn.md

<!-- sase:referenced-by:end -->
