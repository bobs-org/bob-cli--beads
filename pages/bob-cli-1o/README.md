# Bead: bob-cli-1o — Move deferred Pomodoro Task Link descendants with their parent bullet

[Bead Pages](../README.md) / bob-cli-1o

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1m.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1m.land/README.md) · **Size:** small
**Created:** 2026-08-27 13:01:51 EDT · **Closed:** 2026-09-18 12:13:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1c][1] | Both touch buildPomodoroCompletionPlan in task-status-cycler and could collide in the same release. |
| related | [bead:bob-cli-1p][2] | Both fixes change Pomodoro carry-forward planning and classification; coordinate tests and manifest bump if worked concurrently. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1p/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead bob-cli-1m.2 while landing epic bob-cli-1m. Verified independently on bob-plugins master at 66d97cc. A deferred hash-marked Pomodoro Task Link is moved into the follow-on Pomodoro, but its descendant note subtree remains under the closed Pomodoro. This predates bob-cli-1m and was explicitly out of scope. Fix buildPomodoroCompletionPlan to move the whole descendant subtree with the link, preserve source order and cursor accounting, add focused regression coverage, bump task-status-cycler, and deploy.

---

\## Bug

- **Location:** `bob-plugins/plugins/task-status-cycler/main.js: buildPomodoroCompletionPlan movedSourceLines removal`

On current bob-plugins master, pass lines containing an open Pomodoro, a direct child deferred link line ending in #, and a deeper descendant note into buildPomodoroCompletionPlan. The returned edits remove only the direct link line; no edit removes or relocates the descendant, while copiedBulletLines contains only the link.

Ctrl+Enter leaves work notes orphaned one indentation level too deep under the closed Pomodoro instead of preserving them with the deferred Task Link in the new Pomodoro.

## References

- [bead:bob-cli-1m.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1m/bob-cli-1m.2.md)
- [plan:202608/pomodoro\_work\_log\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/pomodoro_work_log_notes.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1o: Move deferred Pomodoro Task Link descendants with their parent bullet [closed]"]
```
