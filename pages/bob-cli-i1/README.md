# Bead: bob-cli-i1 — Resurface tasks waiting on a reply when the linked Gmail thread gets a new message

[Bead Pages](../README.md) / bob-cli-i1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hg.land` · **Size:** large
**Created:** 2026-11-06 17:48:52 EST · **Closed:** 2026-11-08 19:35:18 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hg][1] | Deferred follow-up from the Gmail epic plan §6; builds on what bob-cli-hg shipped |
| related | [bead:bob-cli-ic][2] | Reply detection for linked tasks would likely build on list -r style remote counts; a per-row-tolerant remote count is a prerequisite-quality fix |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hg/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ic/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

When a task links a saved mail note and the task is waiting on someone, Gmail history should resurface that task once a new reply arrives in the linked thread (for example a tickler or Next-lane nudge driven by `bob gmail list -r`-style remote counts), so Bryan stops polling his inbox for replies he is waiting on.


Deferred by plan:202611/bob_gmail.md §6 (epic bob-cli-hg): it changes the task-state model, so it needs its own decision record before any implementation, and the Gmail epic deliberately added no task-state triggers (invariant I1: nothing triggers on task completion or reply).

## Notes

[2026-11-09T00:35:18Z · bob-cli-ii.land] Implemented by epic bob-cli-ii (plan:202611/gmail_sync_reply_watch.md), as that plan directs. bob gmail sync watches every enrolled thread linked from an open task. Bryan's send puts the task on an #awaiting_reply hold with a scheduled nudge date ([?] while that date is in the future). Their reply or a bounce lifts the hold and writes [unblocked:: today], so the task comes back as a TICKLER in the next review (watch phase bob-cli-ii.4 / bob-cli-ii.4.1, commits b4147b0b..5ef66125). The decision record decisions:gmail-reply-wait-is-a-tagged-hold was published, as the reviewer approved.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i1: Resurface tasks waiting on a reply when the linked Gmail thread gets a new message [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hg.land][1] | Check link and status state after a timed-out link/update batch | 2 |
| read-by | [agent:cv][2] | Check whether an existing bead covers Gmail thread refresh/staleness, relevant to the sync report and to the list -r bug | 1 |
| read-by | [agent:research.3m.cld][3] | Prior deferred reply-detection bead; check scope overlap with gmail sync watch research | 1 |
| read-by | [agent:research.3m.final][4] | Verify crontab epic status and deferred reply-detection bead for gmail sync consolidated research | 1 |
| read-by | [agent:research.3m.grk][5] | Need the existing waiting-on-reply Gmail bead as design context for watch/sync | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.cv.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3m.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3m.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3m.grk/README.md

<!-- sase:referenced-by:end -->
