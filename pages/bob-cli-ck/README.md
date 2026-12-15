# Bead: bob-cli-ck — Bob Mac Capture Refs panel: show a vN chip for reread families

[Bead Pages](../README.md) / bob-cli-ck

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-c9.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-c9.land/README.md) · **Size:** medium
**Created:** 2026-10-26 12:54:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-cl][1] | Same reading-number chip for reread families on the other client; keep wording and v1/vN rules consistent |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-cl/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Show a reading-number chip in the Bob Mac Capture Refs panel, matching `bob ref list`/`show`: `vN` for N >= 2, and `v1` on a family root that has later readings. bob-cli-c9 (`bob ref create -f`, rereads named `<root>__vN`) already exposes the data: `bob ref list -f json` rows carry `reading` (null outside a family; 1 for a family root, N for later readings) and `earlier` (`target`, `label`, `kind`), and `bob ref show -f json` adds `later`; see docs/ref.md (JSON section) and the family phase commit 16f86b7d. Per decisions:mac-capture-is-a-thin-client the panel must render only what bob reports (never parse stems such as `__v2`, which can also be natural names like `protocol__v2` with no family). Proposed by bob-cli-c9.6 (PROPOSED FOLLOW-UP note 3) and listed as out of scope in plan:202610/ref_create_force_recapture.md.


bob-cli-c9 is a bob-cli epic whose plan explicitly lists client chips in Bob Mac Capture as out of scope (proposed follow-ups); the work lives in the bob-mac-capture linked repo.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ck: Bob Mac Capture Refs panel: show a vN chip for reread families [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
