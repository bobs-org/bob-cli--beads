# Bead: bob-cli-em — Previewed one-shot ^id backfill for id-less archived task-mention sources in done/

[Bead Pages](../README.md) / bob-cli-em

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e8.land` · **Size:** medium
**Created:** 2026-10-30 11:06:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-e8][1] | Follow-up from the inline task mentions epic (plan 202610/inline_task_mentions.md Follow-ups section) |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-e8/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-e8.9 note #4; listed in the "Follow-ups" section of plan 202610/inline_task_mentions.md (epic bob-cli-e8) as deliberately outside that epic.

Rule M8 / minting in docs/task-relations.md §19: sources in `done/` or the previous daily note are never minted, so an id-less archived task that links another task is silently not listed as a mention ("accepted loss for now"). The research survey for that plan counted roughly 20 such id-less archived sources, mostly the 2026-10-19 "Merged into [[…]]" cancels. The e8.9 vault-copy pilot found 57 mention edges versus the survey's 64, consistent with these unlisted sources.

Proposal: a previewed, one-shot `^id` backfill for those archived sources (mint with the existing `mint_block_id` naming), so the next reconcile lists them. It must preview first (dry run listing every file and line it would touch), write only block IDs, and respect the vault's git/maintenance locks. Decide whether this is a `bob task reconcile` flag, a `bob relations` subcommand, or a one-off script, per the cli_rules memory.


The bob-cli-e8 plan accepted id-less archived sources as a loss and listed a previewed done/ id backfill under Follow-ups, outside the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-em: Previewed one-shot ^id backfill for id-less archived task-mention sources in done/ [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-e8.land][1] | Check link and status state after a timed-out update batch | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |
| read-by | [agent:research.3w.final][3] | Check status of id-less archived mention sources backfill bead cited by grk | 1 |
| read-by | [agent:research.3w.grk][4] | Need the open done/ block-id minting bead for archive reliability findings | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-e8.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3w.final/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3w.grk/README.md

<!-- sase:referenced-by:end -->
