# Bead: bob-cli-un — Album schema-writer e2e full self-test fails: 'repaired source must report no issues' counts warning-severity issues

[Bead Pages](../README.md) / bob-cli-un

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uj.land` · **Size:** small
**Created:** 2026-12-05 15:09:45 EST · **Closed:** 2026-12-06 09:12:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-uk][1] | uk.1 added the album_choice_description_missing warning, which is one of the two warnings tripping this assertion; uk.9/uk.10 may also run this e2e |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uk/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins scripts/obsidian-album-schema-writer-e2e.cjs:670 (repairedEat issues assertion)`

In bob-plugins, run `BOB_BIN=<bob built from bob-cli master> node scripts/obsidian-album-schema-writer-e2e.cjs --self-test`. The full self-test fails at scripts/obsidian-album-schema-writer-e2e.cjs:670-671 with "repaired source must report no issues". (`--reparent-only` passes because it stops earlier.) With the failure message temporarily extended to print `repairedEat.entry.issues`, the land agent saw two warning-severity issues and no errors on bob-cli master 0343abcc:
1. `album_tracks_stale` (warning): "eat.md has 3 missing, stale, or obsolete track page(s); run `bob albums sync`". The scratch vault never syncs tracks, and this code has existed since 410ab898 (album tracks, 2026-12-04).
2. `album_choice_description_missing` (warning): added by bob-cli-uk.1 (3f839e72). It fires on every undescribed choice until the uk backfill.
Root cause: the assertion treats any entry in `issues` as a schema failure. Its intent is that the repaired schema parses cleanly, which means no error-severity issues (or no schema/parse codes). Fix: assert no `severity: "error"` issues, or filter to schema-validity codes, and keep the corrupt-source branch asserting that issues surface. Reported by bob-cli-uj.11 note #3, which saw it on clean master cd2872d7.


The full offline schema-writer self-test cannot pass against current bob, which masks real regressions in the undo-race and later scenarios that run after this assertion.

## Notes

[2026-12-06T12:16:18Z · bob-cli-ur.3] schema_card (bob-cli-ur.3) landed the documented e2e fix in scripts/obsidian-album-schema-writer-e2e.cjs: repaired source now fails only on severity:error issues (album_tracks_stale and album_choice_description_missing warnings no longer trip the assertion). Verified with BOB_BIN against bob 0.6.0 built from this phase: `offline schema-writer self-test complete`. The plugin commit for bob-cli-ur.3 carries the fix.

[2026-12-06T14:12:43Z · bob-cli-ur.land] Fixed by bob-cli-ur.3 in bob-plugins e71130c0: the repaired-source assertion in scripts/obsidian-album-schema-writer-e2e.cjs now fails only on severity:error issues, and the corrupt-source branch still asserts that issues surface. The bob-cli-ur land agent re-verified on bob-plugins master c2a8a686: BOB_BIN=<bob debug build from bob-cli master ed67c2c4> node scripts/obsidian-album-schema-writer-e2e.cjs --self-test printed 'offline schema-writer self-test complete (bob 0.6.0)'.

## +1 Evidence

> **+1** by `bob-cli-uk.land` · 2026-12-06 07:50:37 EST
> **Observed since:** 2026-12-06 07:02:01 EST
>
> bob-cli-uk.9 #3 reproduced it independently: obsidian-album-schema-writer-e2e --self-test fails at repaired-source-must-report-no-issues because undescribed fixture choices raise album_choice_description_missing. bob-cli-ur.1 (4a9bdfd9) adds album_field_description_missing, a third warning that trips the same assertion. The uk vault backfill does not touch the e2e fixture, so asserting no error-severity issues is still the fix.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-un: Album schema-writer e2e full self-test fails: 'repaired source must report no issues' counts warning-severity issues [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ur.3][1] | Check if schema-writer e2e warning-as-failure fix is still needed before schema_card | 2 |
| read-by | [agent:bob-cli-ur.land][2] | ur.3 landed the schema-writer e2e fix; check whether un is resolved | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ur.land/README.md

<!-- sase:referenced-by:end -->
