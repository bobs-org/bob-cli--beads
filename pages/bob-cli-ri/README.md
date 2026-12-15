# Bead: bob-cli-ri — bob-ledger-tools catalog data services spawn bob areas/projects/notebooks/albums list on every file-open and active-leaf-change

[Bead Pages](../README.md) / bob-cli-ri

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qq.10.land` · **Size:** medium
**Created:** 2026-11-27 18:08:08 EST

## Description

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/241ag, 241ab, 241a, 241m, 241j data services (file-open/active-leaf-change revalidation)`

In bob-plugins `plugins/bob-ledger-tools/src`, every catalog data service registers
`file-open` and `active-leaf-change` workspace listeners that schedule a forced
report refresh whenever the service has any subscriber:
`241ag-plugin-areas-data-service.js:328` (`areasScheduleRevalidate` → `apiAreasReport({ force: true })`),
`241ab-plugin-projects-data-service.js:710`, `241a-plugin-notebook-data.js:855`,
`241m-plugin-album-data-service.js:633`, and `241j-plugin-bank-data.js:589-590`.
The inline catalog painters (`241aj`, `241ae`, `241d`, `241q`, `241t`) subscribe for
the plugin's whole lifetime, so the services always have subscribers. Since cabinets
went live (bob-plugins 64268af9), `241al` subscribes too.

Result: every note switch spawns `bob areas list`, `bob projects list`,
`bob notebooks list`, `bob albums list`, and bank config/report (4-5 bob processes)
after a 300 ms debounce, even when no visible note shows any catalog. The results can
also land inside a later open and repaint it.

Repro: in a scratch vault with a bob shim that logs its argv, switch between plain
notes that have no catalogs. Each switch logs one round of list/report invocations.
bob-cli-qq.10.1 observed it while profiling the cabinets Reading paint
(file:explicit:99309d341ce63ec6d8668bdf has the mark timelines).

Proposed remediation (needs a decision): revalidate on vault `modify`/`create`/`delete`
events for catalog-relevant files, or only while a visible surface needs the report.
Drop the unconditional workspace-event revalidation.


Every Obsidian note switch costs 4-5 bob subprocesses on every desktop host. That adds
load during ordinary editing, and late results can repaint the next note mid-open,
which competes with the cabinets Reading paint budget. This behavior predates cabinets
(the inline painters already subscribed permanently), so it is not cabinets-caused.

## Notes

[2026-11-27T23:14:06Z · bob-cli-qq.10.land] RELATED: bob-cli-p2 (same workspace-event refresh lanes; p2 wants failure caching/backoff, this wants no success-path revalidation per note switch). Proposing phase bob-cli-qq.10.1 (perf profile notes #8 and #13).

## +1 Evidence

> **+1** by `bob-cli-s9.19.7.land` · 2026-12-07 10:52:06 EST
> **Observed since:** 2026-12-07 10:42:37 EST
>
> Same root cause on the vault-write path, found by the bob-cli-s9.19.7 land agent (2026-12-07, bob-plugins 48c26af1). 241m albumHandleMetadataChanged and albumHandleVaultEvent gate on albumRelevantPath (241l), which accepts every non-hidden .md. So every unrelated note write calls apiAlbumInvalidate. That runs albumNotify on every permanent subscriber (Track Card 249zf4, album catalog 241q, album records 241t, links walker footer 124), and albumScheduleRevalidate spawns bob albums list 300 ms later, even when no album surface is visible. Live measurement by bob-cli-s9.19.7.4 (file:explicit:6a3801a08d516d4a814c175c), scratch vault with 20 unrelated notes created: 42 Track Card schedule attempts and 2 Track editor refreshes, all from the album bus. Remedy is the one this task proposes: revalidate only for album-relevant paths or while a visible surface needs the report. The Track Card's own refresh gating is being finished as bob-cli-s9.19.7 epic work, but that does not stop the service-level spawn.
>
> **References:** file:explicit:6a3801a08d516d4a814c175c

## References

- file:explicit:99309d341ce63ec6d8668bdf
- file:explicit:6a3801a08d516d4a814c175c

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ri: bob-ledger-tools catalog data services spawn bob areas/projects/notebooks/albums list on every file-open and active-leaf-change [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-qq.10.land][1] | Check link/status state after a timed-out command | 3 |
| read-by | [agent:research.6r.final][2] | Consolidating cabinet cardinality research; verifying open beads a peer report cited as coordination risks | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.final/README.md

<!-- sase:referenced-by:end -->
