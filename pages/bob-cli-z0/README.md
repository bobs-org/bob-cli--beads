# Bead: bob-cli-z0 — Universal note snapshots: one archive-first engine for every note Bob prints

[Bead Pages](../README.md) / bob-cli-z0

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6v.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6v.plan.md) · **Assignee:** `bob-cli-z0.land`
**Created:** 2026-12-15 10:32:48 EST
**Plan:** [202612/universal\_note\_snapshots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/universal_note_snapshots.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/universal_note_snapshots.md

<!-- sase:links:end -->

## Description

`gs` (or `bob snapshots keep`) on any eligible note (prose, album, track, record, project, area, notebook, or ordinary note) keeps the exact bytes of everything its print reads before printing a reading copy from those bytes. Every eligible card shows that history in one Snapshots cabinet, and an album keeps one history for its album, track, and record prints.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-z0.1](bob-cli-z0.1.md) | Vault Git writes never escape to an enclosing repository | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.10](bob-cli-z0.10.md) | Kind-aware bob snapshots diff | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.11](bob-cli-z0.11.md) | Exact-match vault-Git backfill with bob snapshots recover | ✓ closed | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.12](bob-cli-z0.12.md) | Shared SnapshotService in bob-ledger-tools | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.13](bob-cli-z0.13.md) | Universal gs and the species-aware Snapshot sheet | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.14](bob-cli-z0.14.md) | Snapshots cabinet on every eligible card | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.15](bob-cli-z0.15.md) | Contents-first version sheet and the Ref Card Printed-from strip | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.16](bob-cli-z0.16.md) | Docs, live recovery, live acceptance, and memory | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.2](bob-cli-z0.2.md) | Shared write-once version store with a legacy prose union reader | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.3](bob-cli-z0.3.md) | A second same-day print never silently replaces a queued PDF | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.4](bob-cli-z0.4.md) | Source-set capture and kept-source rendering for single-note subjects | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.5](bob-cli-z0.5.md) | Kept-universe album loader and album-family subjects | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.6](bob-cli-z0.6.md) | Eligibility, derived history, and the read-only bob snapshots commands | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.7](bob-cli-z0.7.md) | Reading copies printed from any kept version, deduplicated per target | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z0.8](bob-cli-z0.8.md) | bob snapshots keep | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z0.9](bob-cli-z0.9.md) | bob ref create keeps a version first for every eligible kind | ◐ in_progress | small | 2026-12-15 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z0: Universal note snapshots: one archive-first engine for every note Bob prints [in_progress]"]
    n1["bob-cli-z0.1: Vault Git writes never escape to an enclosing repository [closed]"]
    n2["bob-cli-z0.10: Kind-aware bob snapshots diff [closed]"]
    n3["bob-cli-z0.11: Exact-match vault-Git backfill with bob snapshots recover [closed]"]
    n4["bob-cli-z0.12: Shared SnapshotService in bob-ledger-tools [in_progress]"]
    n5["bob-cli-z0.13: Universal gs and the species-aware Snapshot sheet [in_progress]"]
    n6["bob-cli-z0.14: Snapshots cabinet on every eligible card [in_progress]"]
    n7["bob-cli-z0.15: Contents-first version sheet and the Ref Card Printed-from strip [in_progress]"]
    n8["bob-cli-z0.16: Docs, live recovery, live acceptance, and memory [in_progress]"]
    n9["bob-cli-z0.2: Shared write-once version store with a legacy prose union reader [closed]"]
    n10["bob-cli-z0.3: A second same-day print never silently replaces a queued PDF [closed]"]
    n11["bob-cli-z0.4: Source-set capture and kept-source rendering for single-note subjects [closed]"]
    n12["bob-cli-z0.5: Kept-universe album loader and album-family subjects [closed]"]
    n13["bob-cli-z0.6: Eligibility, derived history, and the read-only bob snapshots commands [closed]"]
    n14["bob-cli-z0.7: Reading copies printed from any kept version, deduplicated per target [closed]"]
    n15["bob-cli-z0.8: bob snapshots keep [in_progress]"]
    n16["bob-cli-z0.9: bob ref create keeps a version first for every eligible kind [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n1 -.-> n3
    n1 -.-> n10
    n1 -.-> n15
    n2 -.-> n7
    n3 -.-> n8
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n13
    n10 -.-> n15
    n11 -.-> n12
    n12 -.-> n13
    n13 -.-> n2
    n13 -.-> n3
    n13 -.-> n14
    n14 -.-> n15
    n15 -.-> n4
    n15 -.-> n16
    n16 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-z0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.1/README.md) | [bob-cli-z0.1](bob-cli-z0.1.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.10/README.md) | [bob-cli-z0.10](bob-cli-z0.10.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.11/README.md) | [bob-cli-z0.11](bob-cli-z0.11.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.12/README.md) | [bob-cli-z0.12](bob-cli-z0.12.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.13/README.md) | [bob-cli-z0.13](bob-cli-z0.13.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.14](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.14/README.md) | [bob-cli-z0.14](bob-cli-z0.14.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.15](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.15/README.md) | [bob-cli-z0.15](bob-cli-z0.15.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.16](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.16/README.md) | [bob-cli-z0.16](bob-cli-z0.16.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md) | [bob-cli-z0.2](bob-cli-z0.2.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md) | [bob-cli-z0.3](bob-cli-z0.3.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md) | [bob-cli-z0.4](bob-cli-z0.4.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md) | [bob-cli-z0.5](bob-cli-z0.5.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md) | [bob-cli-z0.6](bob-cli-z0.6.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.7/README.md) | [bob-cli-z0.7](bob-cli-z0.7.md) | 1 |
| [bbugyi200.athena.bob-cli-z0.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.8/README.md) | [bob-cli-z0.8](bob-cli-z0.8.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.9/README.md) | [bob-cli-z0.9](bob-cli-z0.9.md) | 0 |
| [bbugyi200.athena.bob-cli-z0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.land/README.md) | [bob-cli-z0](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72ba354`](https://github.com/bobs-org/bob-cli/commit/72ba35417effcde9eac8816cd1f4ef6a4f2ae9c9) | fix(vault-git): never commit, sync, or intake into a repository that encloses the vault | [bob-cli-z0.1](bob-cli-z0.1.md) | 2026-12-15 11:11:03 EST |
| bob-cli | [`3ff7cf4`](https://github.com/bobs-org/bob-cli/commit/3ff7cf468d2d9430b2c7f1fc26499dc594927bcf) | feat(snapshots): capture note source sets and verify prints from kept bytes | [bob-cli-z0.4](bob-cli-z0.4.md) | 2026-12-15 11:43:59 EST |
| bob-cli | [`855d292`](https://github.com/bobs-org/bob-cli/commit/855d292bd5d4a07bd71e5f29772b91eec0896637) | feat(snapshots): extract a shared write-once version store with a legacy prose union reader | [bob-cli-z0.2](bob-cli-z0.2.md) | 2026-12-15 11:51:56 EST |
| bob-cli | [`5b33adc`](https://github.com/bobs-org/bob-cli/commit/5b33adc464dcc2d62359a79ef85913ef9989b674) | fix(ref): never silently replace a queued same-day snapshot PDF | [bob-cli-z0.3](bob-cli-z0.3.md) | 2026-12-15 12:03:06 EST |
| bob-cli | [`36c7ed8`](https://github.com/bobs-org/bob-cli/commit/36c7ed81cd36eeb8462034ef77cf8a0835a4c780) | feat(snapshots): keep an album as one subject and print it from kept files only | [bob-cli-z0.5](bob-cli-z0.5.md) | 2026-12-15 13:28:12 EST |
| bob-cli | [`6a4dbb6`](https://github.com/bobs-org/bob-cli/commit/6a4dbb6764055ba8fd9a5375ae19737d487da157) | feat(snapshots): add eligibility, derived history, live drift, and read-only bob snapshots list/show/check | [bob-cli-z0.6](bob-cli-z0.6.md) | 2026-12-15 15:50:32 EST |
| bob-cli | [`4e446ee`](https://github.com/bobs-org/bob-cli/commit/4e446ee20764b9967a9afac32b604f9e6c3bf610) | feat(snapshots): add kind-aware bob snapshots diff with snapshot\_diff\_v1 JSON | [bob-cli-z0.10](bob-cli-z0.10.md) | 2026-12-15 17:26:48 EST |
| bob-cli | [`9afe5a6`](https://github.com/bobs-org/bob-cli/commit/9afe5a6ba499f93f5c58d16e288f4c5d646e2cba) | feat(snapshots): print reading copies from any kept version, one per (version, target, options) | [bob-cli-z0.7](bob-cli-z0.7.md) | 2026-12-15 18:16:24 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z0.2][1] | see sibling phase statuses to avoid conflicting edits | 2 |
| read-by | [agent:bob-cli-z0.3][2] | Epic context and sibling phase statuses | 1 |
| read-by | [agent:bob-cli-z0.4][3] | Check sibling phase status for epic | 1 |
| read-by | [agent:bob-cli-z0.5][4] | see sibling phase statuses to avoid conflicting edits | 1 |
| read-by | [agent:bob-cli-z0.6][5] | Check sibling phase statuses to avoid conflicting edits | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-z0.6/README.md

<!-- sase:referenced-by:end -->
