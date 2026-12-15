# Bead: bob-cli-en — Check merged 🪢 LINKED FROM row usability once mentions are in daily use; split mentions to their own row if confusing

[Bead Pages](../README.md) / bob-cli-en

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e8.land` · **Size:** small
**Created:** 2026-10-30 11:06:37 EDT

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

Proposed by bob-cli-e8.9 note #5; listed in the "Follow-ups" section of plan 202610/inline_task_mentions.md (epic bob-cli-e8), matching the research report's reopen trigger.

bob-cli-e8 merged inert `(💬 mentions)` entries into the existing 🪢 LINKED FROM row (relations first, a dotted divider, then mention rows with `💬 mentioned in` / `💬 embedded in` pills). Mentions shipped enabled by default (relations.linked_from_mentions: true) on 2026-10-30. The e8.9 pilot could not run `npm run smoke:obsidian` on apollo (no /snap/bin/obsidian), so no human visual check of the rows, pills, quote line, and context card has happened yet.

Proposal: after Bryan has used the feature for a while, check whether he can tell at a glance why each LINKED FROM entry exists (relation vs mention vs embed), in light and dark themes, in Live Preview and Reading view. If he cannot, move mentions to a separate typed row; the typed relation/mention kinds in Rust and both plugins make that migration mechanical.


Needs Bryan's judgment after real use of the shipped feature; the bob-cli-e8 plan listed this usability check under Follow-ups rather than as an epic phase.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-en: Check merged 🪢 LINKED FROM row usability once mentions are in daily use; split mentions to their own row if confusing [ready]"]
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
