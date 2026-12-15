# Bead: bob-cli-i4 — Opt-in unlabel of the Gmail bob label after a verified bob gmail pull

[Bead Pages](../README.md) / bob-cli-i4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hg.land` · **Size:** large
**Created:** 2026-11-06 17:49:10 EST · **Closed:** 2026-11-13 07:51:55 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hg][1] | Deferred follow-up from the Gmail epic plan §6; builds on what bob-cli-hg shipped |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hg/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

An opt-in `gmail.pull` setting that removes the `bob` label from a thread after `bob gmail pull` has verifiably saved it and filed its task in gmail_inbox.md, so the phone's `bob` label view stays a to-file queue instead of growing forever.


Deferred by plan:202611/bob_gmail.md §6 (epic bob-cli-hg). It needs the broader gmail.modify scope and a Gmail mutation, while the epic's invariant I1 kept Gmail the system of record with no label, archive, read-state, or trash changes; pull is read-only and idempotent by thread id today.

## Notes

[2026-11-13T12:51:55Z · bob-cli-kx.2.1.8.land] Superseded by the accepted bead_i4 = close decision in plan:202611/gmail_archive_on_task_close.md and completed core phase bob-cli-kx.2. Removing the bob enrollment label after pull would erase the live consent signal that gates archive-on-close. The phone-queue goal can use a nested-label scheme while preserving that consent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i4: Opt-in unlabel of the Gmail bob label after a verified bob gmail pull [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3m.grk][1] | Need the opt-in unlabel-after-pull bead because watch/sync may obsolete pull | 1 |
| read-by | [agent:research.4d.cld][2] | Existing opt-in bead for Gmail-side state on task close; relevant to designing gmail archive-on-close | 1 |
| read-by | [agent:research.4d.final][3] | Consolidated gmail archive-on-close design conflicts with the unlabel-after-pull bead; confirming its scope and status | 1 |
| read-by | [agent:research.4d.grk][4] | Need the deferred Gmail mutation follow-up that the reply-watch plan named as out of scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3m.grk/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4d.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4d.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.4d.grk/README.md

<!-- sase:referenced-by:end -->
