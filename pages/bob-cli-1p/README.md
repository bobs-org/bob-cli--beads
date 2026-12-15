# Bead: bob-cli-1p — Restrict Pomodoro carry-forward classification to direct child bullets

[Bead Pages](../README.md) / bob-cli-1p

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1m.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1m.land/README.md) · **Size:** small
**Created:** 2026-08-27 13:02:22 EDT · **Closed:** 2026-09-18 12:13:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1c][1] | Both touch task-status-cycler Pomodoro completion helpers and could collide in the same release. |
| related | [bead:bob-cli-1o][2] | Both fixes change Pomodoro carry-forward planning and classification; coordinate tests and manifest bump if worked concurrently. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1c/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1o/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead bob-cli-1m.2 while landing epic bob-cli-1m. Verified independently on bob-plugins master at 66d97cc. classifyPomodoroSubBullets scans every physical line in the Pomodoro child range, so a deeper descendant line containing a block link is independently classified and carried into the follow-on Pomodoro with deep indentation. This predates bob-cli-1m and was explicitly out of scope. Restrict carry-forward and transcluded-task classification to direct children of the Pomodoro while leaving descendant note trees in place, add focused regression coverage, bump task-status-cycler, and deploy.

---

\## Bug

- **Location:** `bob-plugins/plugins/task-status-cycler/main.js: classifyPomodoroSubBullets flat range scan`

On current bob-plugins master, classify a Pomodoro range containing one direct child Task Link and beneath it a more deeply indented descendant block link. classifyPomodoroSubBullets returns both physical lines in copyableTaskLinkBullets, and buildPomodoroCompletionPlan carries both into copiedBulletLines.

Ctrl+Enter duplicates descendant note links into the next Pomodoro as malformed deeply indented carry-forward bullets instead of treating only direct Pomodoro child bullets as work items.

## References

- [bead:bob-cli-1m.2](https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1m/bob-cli-1m.2.md)
- [plan:202608/pomodoro\_work\_log\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/pomodoro_work_log_notes.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1p: Restrict Pomodoro carry-forward classification to direct child bullets [closed]"]
```
