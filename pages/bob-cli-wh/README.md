# Bead: bob-cli-wh — Album-wide record section catalog for the record - # menu from warm state

[Bead Pages](../README.md) / bob-cli-wh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Size:** large
**Created:** 2026-12-09 19:20:26 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wc][1] | Rejected section_catalog = album_wide branch of this epic |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Extend the record `- #` section menu (bob capture-complete context `record_section`) with an album-wide catalog: after the current record's own `##` sections, list H2 names used by sibling records in the same album, deduped case-folded and most-used first. Serve them from a new validated warm-state `vault_cache` namespace of per-record H2 name sets patched on change, never reading bodies per keystroke; add file-open counter and N-vs-4N guards and bench first-open on the eat and zettel albums against the capture latency budgets (menu keystroke <= 50 ms, first open <= 100 ms Mac p95). This is the rejected `section_catalog = album_wide` branch of plan:202612/record_ref_plus_and_sections.md, listed there as follow-up #2; filed by the bob-cli-wc land agent.


Bryan chose `section_catalog = record_only` for bob-cli-wc because an album-wide list needs every record body per keystroke without a new cache; the plan names the warm-state catalog as a separate follow-up.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wh: Album-wide record section catalog for the record - # menu from warm state [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
