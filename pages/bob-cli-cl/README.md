# Bead: bob-cli-cl — bob-plugins reading board: show a vN chip for reread families

[Bead Pages](../README.md) / bob-cli-cl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md) · **Size:** medium
**Created:** 2026-10-26 12:54:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ck][1] | Same reading-number chip for reread families on the other client; keep wording and v1/vN rules consistent |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ck/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Show a reading-number chip on the bob-plugins reading board for reread families: `vN` for N >= 2, and `v1` on a family root that has later readings, matching `bob ref list`/`show`. The data comes from bob: `bob ref list -f json` rows carry `reading` (null outside a family) and `earlier`; `bob ref show -f json` adds `later` (docs/ref.md JSON section; family phase commit 16f86b7d of bob-cli-c9). Do not infer families from `__vN` stems (a natural `protocol__v2` is reading 1 with no family). Proposed by bob-cli-c9.6 (PROPOSED FOLLOW-UP note 4) and listed as out of scope in plan:202610/ref_create_force_recapture.md.


bob-cli-c9 is a bob-cli epic whose plan explicitly lists client chips in bob-plugins as out of scope (proposed follow-ups); the work lives in the bob-plugins linked repo and deploys via bob plugins sync.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-cl: bob-plugins reading board: show a vN chip for reread families [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
