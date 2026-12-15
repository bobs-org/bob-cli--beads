# Bead: bob-cli-i5 — Recipient completion in the Bob Mail New email modal from saved mail participants

[Bead Pages](../README.md) / bob-cli-i5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-hg.land` · **Size:** large
**Created:** 2026-11-06 17:49:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hg][1] | Deferred follow-up from the Gmail epic plan §6; builds on what bob-cli-hg shipped |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hg/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Suggest recipients in the Bob Mail "New email" modal (To/Cc) from participants of saved mail notes, served by bob (for example a completion or search source over the mail index) so the plugin stays a thin client of bob.


Deferred by plan:202611/bob_gmail.md §6 (epic bob-cli-hg). The compose phases shipped plain To/Subject entry; recipient completion spans a new bob read surface plus the bob-plugins modal and was explicitly left out of the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-i5: Recipient completion in the Bob Mail New email modal from saved mail participants [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hg.land][1] | Check link and status state after a timed-out link/update batch | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-hg.land/README.md

<!-- sase:referenced-by:end -->
