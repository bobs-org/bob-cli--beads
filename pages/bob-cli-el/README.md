# Bead: bob-cli-el — Render source-side 💬 mention pills: show the mentioned task's status on inline task links in the mentioning task

[Bead Pages](../README.md) / bob-cli-el

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-e8.land` · **Size:** large
**Created:** 2026-10-30 11:06:21 EDT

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

Proposed by bob-cli-e8.9 note #3; listed in the "Follow-ups" section of plan 202610/inline_task_mentions.md (epic bob-cli-e8) as deliberately outside that epic.

bob-cli-e8 made a block link in task S's own text show up on the target T (an inert `(💬 mentions)` entry on T's LINKED FROM line, with a pill, live quote, and context card in bob-ledger-tools). The mentioning side is still a plain Obsidian link: nothing on S shows T's status.

Proposal: render the inline task link on the mentioning task S as a status pill (T's status mini-checkbox plus a short title, in the existing bob-dep-chip language), in Live Preview and Reading view. Needs design: which sites get pills (title, child notes, logs), how embeds and struck `~~[[…]]~~` links render, interaction with Obsidian's link click/hover, and no new colour (contract §10). Reuse the relationIndex v2 `scanMentions` occurrences for positions.


The bob-cli-e8 plan (Follow-ups section) explicitly excluded source-side mention pills; that epic only surfaces mentions on the target's LINKED FROM row.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-el: Render source-side 💬 mention pills: show the mentioned task's status on inline task links in the mentioning task [ready]"]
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
