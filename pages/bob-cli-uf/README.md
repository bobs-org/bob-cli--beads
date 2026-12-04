# Bead: bob-cli-uf — Restore . → @ and \\ → # at an empty capture-item start

[Bead Pages](../README.md) / bob-cli-uf

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.68.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.68.final.w0.md) · **Assignee:** `bob-cli-uf.land`
**Created:** 2026-12-04 12:46:06 EST
**Plan:** [202612/item\_start\_alias\_restore.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/item_start_alias_restore.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/item_start_alias_restore.md

<!-- sase:links:end -->

## Description

At an empty capture-item start, `.` types `@` and `\` types `#` again, while `/` and `//` stay whole-draft Go To and every mid-line alias is unchanged, in bob-cli and in Bob Mac Capture's docs, tests, and escapes.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-uf.1](bob-cli-uf.1.md) | bob-cli: item-start . types @ and \\ types # | ✓ closed | medium | 2026-12-04 | 1 | 1 |
| [bob-cli-uf.2](bob-cli-uf.2.md) | Mac Capture: make the restored item-start aliases the default | ◐ in_progress | medium | 2026-12-04 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uf: Restore . → @ and \\ → # at an empty capture-item start [in_progress]"]
    n1["bob-cli-uf.1: bob-cli: item-start . types @ and \\ types # [closed]"]
    n2["bob-cli-uf.2: Mac Capture: make the restored item-start aliases the default [in_progress]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uf.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md) | [bob-cli-uf.1](bob-cli-uf.1.md) | 1 |
| [bbugyi200.athena.bob-cli-uf.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uf.2.md) | [bob-cli-uf.2](bob-cli-uf.2.md) | 1 |
| [bbugyi200.athena.bob-cli-uf.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.land/README.md) | [bob-cli-uf](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6c3fdb`](https://github.com/bobs-org/bob-cli/commit/b6c3fdbb303fc5b1d06f8ed4f2fe692b3a82c5c4) | feat(capture): type @ from an item-start dot and # from an item-start backslash | [bob-cli-uf.1](bob-cli-uf.1.md) | 2026-12-04 13:26:46 EST |
| bob-mac-capture | [`bob-mac-capture@36ddf4e`](https://github.com/bobs-org/bob-mac-capture/commit/36ddf4ed2102bfacf10700a7c8ed85faeb1d02cc) | feat(mac-capture): document and test item-start . for @ and \\ for # | [bob-cli-uf.2](bob-cli-uf.2.md) | 2026-12-04 13:55:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uf.1][1] | epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uf.1/README.md

<!-- sase:referenced-by:end -->
