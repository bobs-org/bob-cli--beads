# Bead: bob-cli-5e — Add a Ref Job glossary term

[Bead Pages](../README.md) / bob-cli-5e

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** small
**Created:** 2026-10-07 12:15:19 EDT

## Description

\## Memory update

- **Path:** `glossary.md`

Add a glossary term **Ref Job** (glossary web, new strand), proposed by bob-cli-52.9 note #3 for epic bob-cli-52:

A Ref Job is one durable request to clip a link into the reading queue. It is a JSON file in the spool under `${XDG_STATE_HOME:-~/.local/state}/bob-cli/ref/jobs/` (pending/, running/, stuck/, done.jsonl). `bob capture` (and Bob Mac Capture through it) queues one per bare-link reference item, and a detached single-flight worker (`bob ref jobs run`) clips it through the shared ingest. It ends as clipped, already in library, already queued, or fell back. A fallback writes the original inbox task plus a ⚠️ note. `bob ref jobs` lists recent jobs. A job is not a ref note: `bob ref scan` writes the note later from the clipped intake PDF. Link to Reference Note, Inbox File, and the bare-link decision record once it exists.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5e: Add a Ref Job glossary term [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |
| read-by | [agent:research.3b.cld][5] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
