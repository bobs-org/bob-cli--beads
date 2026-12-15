# Bead: bob-cli-ek — Linked-from stage: ⇧↵ on a 💬 mention row turns it into a relation (opens S's Links stage prefilled with T)

[Bead Pages](../README.md) / bob-cli-ek

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e8.land` · **Size:** medium
**Created:** 2026-10-30 11:06:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e8][1] | Follow-up from the inline task mentions epic (plan 202610/inline_task_mentions.md Follow-ups section) |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-e8.9 note #2; listed in the "Follow-ups" section of plan 202610/inline_task_mentions.md (epic bob-cli-e8) as deliberately outside that epic.

Today a `(💬 mentions)` entry on T's 🪢 LINKED FROM line is inert: the Linked-from stage (bob-navigation-hotkeys) refuses toggle/remove on mention rows, and docs/guides/see-task-mentions.md tells Bryan to turn a mention into a relation by hand (add a LINKS entry from S with `~`/`~~` or Task Card `l`/`⇧L`).

Proposal: ⇧↵ on a mention row in the Linked-from stage opens S's Links stage prefilled with T as the target. A label is prefilled only from non-closing labels, so a prose "Duplicate of [[…]]" never prefills a configured `relations.cancel_labels` / `complete_labels` entry. Once the relation is written, the existing identity delta replaces the mention entry (relation wins, M7 in docs/task-relations.md §19). Update the stage footer hints, docs/task-relations.md §9/§19, the nav docs, and the guide.


The bob-cli-e8 plan (Follow-ups section) explicitly excluded 'Make it a relation…' from the inline task mentions epic, which shipped mentions as inert entries with no gestures.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ek: Linked-from stage: ⇧↵ on a 💬 mention row turns it into a relation (opens S's Links stage prefilled with T) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-e8.land][1] | Check link and status state after a timed-out update batch | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
