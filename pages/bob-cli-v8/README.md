# Bead: bob-cli-v8 — bob task reconcile deletes authored notes with a canceled task's Pomodoro link bullet

[Bead Pages](../README.md) / bob-cli-v8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ux.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md) · **Size:** medium
**Created:** 2026-12-06 15:52:08 EST · **Closed:** 2026-12-12 11:25:01 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7q][1] | Closed sibling parity task for blocked-link consumption keep-notes; this bug is the canceled-reference pass it did not cover |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7q/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/task_status_hooks/structure.rs canceled-reference pass (~L208-240)`

1. In today's daily note, under an open Pomodoro, put a dedicated link bullet with an authored child note:
   `- [[proj#^t]]` / `  - my note about t`.
2. Cancel `proj#^t` by hand (`- [-] ... [cancelled:: <today>]`) so no cancel writer prunes it.
3. Run `bob task reconcile`.
Result: the whole bullet subtree is deleted, including the authored child note. Root cause: the canceled-reference pass in `src/native/task_status_hooks/structure.rs` (~lines 208-240, "Cancellation owns the complete list-item subtree") does `deleted_lines.extend(bullet.line_index..bullet.end_line)` for any open-Pomodoro bullet linking an all-canceled reference, with no keep-notes handling. By contrast the immediate cancel prune (`task_cancel::prune::prune_daily`, used by the Task Card picker and the bob-cli-ux project cascade) and capture consumption (`apply_blocked_consumption_with_options` with `keep_notes`) keep authored notes, per decisions:consumption-keeps-notes-and-recorded-time. Related but distinct: bob-cli-7q (closed) covered blocked-link consumption parity, not this canceled-reference pass.


Silent loss of authored Pomodoro notes whenever a linked task is cancelled by a path that leaves its link for reconcile (hand edits, Tasks checkbox, mobile, older plugin builds). Contradicts decisions:consumption-keeps-notes-and-recorded-time; docs/projects.md and docs/task-status-hooks.md describe the divergence but do not justify dropping notes.

## Notes

[2026-12-12T16:25:01Z · bob-cli-x9.2] Fixed in bob-cli-x9.2. Before: the new CLI tests task_status_hooks_keeps_notes_under_canceled_references and completion_keeps_notes_under_a_canceled_link failed at 2e0f8cef; reconcile deleted the notes, the live sibling links, and the whole running Pomodoro. After: both pass. A canceled link with surviving child list items becomes the task's plain text, mixed lines lose only the link, and a bare link bullet is still removed. Replayed this bead's steps with the built binary: the dry run listed the same changes as the live run, and a second run reported no changes. just check and just docs-check pass locally; remote CI has not run on this change yet.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v8: bob task reconcile deletes authored notes with a canceled task's Pomodoro link bullet [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.land][1] | Check status and links after the timed-out link/update command | 1 |
| read-by | [agent:bob-cli-x9.2][2] | Original bug report for this phase | 3 |
| read-by | [agent:bob-cli-x9.5][3] | See how earlier phases of this epic closed their task beads | 1 |
| read-by | [agent:research.6i.cdx][4] | Record current statuses for the independent top-ten recommendation | 2 |
| read-by | [agent:research.6i.final][5] | Lead researcher: verify status/size of candidate beads for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][6] | Verify highest-impact product-bug task beads against current code | 1 |
| read-by | [agent:research.6i.mus][7] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x9.5/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
