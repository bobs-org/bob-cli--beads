# Bead: bob-cli-wj — bob records links JSON and a record\_link\_broken finding in bob albums check

[Bead Pages](../README.md) / bob-cli-wj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Size:** large
**Created:** 2026-12-09 19:20:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wc][1] | Exposes this epic's Record Link rule outside the plugin |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Add `bob records links <album/stem> -f json` (outbound, inbound, and broken same-album Record Links for one record) and a `record_link_broken` finding in `bob albums check`, both following the Record Link rule in bob-cli docs/records.md "Record links" and sharing fixtures with bob-plugins' Record Link index (plugins/bob-ledger-tools/src/242ib-plugin-record-links-model.js). Gives agents and scripts the same data the Links cabinet shows and lets album checks catch `[[<album>/missing]]` links. Listed as follow-up #5 in plan:202612/record_ref_plus_and_sections.md; filed by the bob-cli-wc land agent.


bob-cli-wc built the Record Link index only inside the Obsidian plugin (read-only, for the Links cabinet); a bob-cli command and an albums-check finding are new CLI surfaces the plan deferred.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wj: bob records links JSON and a record_link_broken finding in bob albums check [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
