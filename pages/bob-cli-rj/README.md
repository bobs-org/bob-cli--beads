# Bead: bob-cli-rj — Records cabinet head reads "Records · Records" when the stored \[!records\] head is bare

[Bead Pages](../README.md) / bob-cli-rj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qq.10.land` · **Size:** small
**Created:** 2026-11-27 18:14:16 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241tb-plugin-cabinet-records.js cabinetRecordsSummaryFor (lines 192-199, 507)`

Root cause: `cabinetRecordsSummaryFor` in bob-plugins
`plugins/bob-ledger-tools/src/241tb-plugin-cabinet-records.js:192-199` builds the Records
cabinet summary from the stored `> [!records]` head title plus an optional
` · by <field>` grouping suffix. When the head is bare (`> [!records]` with no tally) and
the album has no `group_field`, the summary falls back to the literal `"Records"`
(`summary || "Records"` at line 199, and again at line 507). The chrome
(`240wk-plugin-cabinet-chrome.js:107-118`) renders `noun · summary`, so the header reads
"Records · Records".

Repro: an album note whose `## Records` callout head is a bare `> [!records]`. The
cabinets runner fixture uses one, so every album capture would show it if the card head
were in frame (see the companion runner-fidelity task). One live album has a bare head.
bob's own index writer (`src/native/albums/index.rs`) always emits a tally head, so the
case is an unsynced or hand-written index.

Fix options (proposed by bob-cli-qq.10.4 note #1): omit the summary when it would only
repeat the noun, or show a record count derived from the region or the album report.
Add a `scripts/test-ledger-tools-cabinets-records.cjs` case for the bare head.


Low: a redundant cabinet header on albums whose stored Records index has a bare head. Rows, absorption, and fail-open are unaffected.

## References

- file:explicit:5bf65e106cb27f85a4297967

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rj: Records cabinet head reads \"Records · Records\" when the stored [!records] head is bare [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6r.final][1] | Consolidating cabinet cardinality research; verifying open beads a peer report cited as coordination risks | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.final/README.md

<!-- sase:referenced-by:end -->
