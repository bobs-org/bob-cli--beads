# Bead: bob-cli-tv — Gap Notes follow their stretch

[Bead Pages](../README.md) / bob-cli-tv

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1jn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1jn.md) · **Assignee:** `bob-cli-tv.land`
**Created:** 2026-12-03 13:35:05 EST
**Plan:** [202612/gap\_notes\_follow\_their\_stretch.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/gap_notes_follow_their_stretch.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes_follow_their_stretch.md

<!-- sase:links:end -->

## Description

A Gap Note's time always reads where its stretch starts. When x= or any Bob write records part of a noted gap, the note moves to the rest of its stretch. bob gaps check reports every note that is off its gap, and bob task reconcile (the bob tick tasks step) corrects the ones the ledger proves.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-tv.1](bob-cli-tv.1.md) | Follow engine, pin mover, vectors, capture, contract docs, and memory | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tv.2](bob-cli-tv.2.md) | bob gaps check, bob gaps note -m, and list hints | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-tv.3](bob-cli-tv.3.md) | Reconcile follows and repairs today's Gap Notes | ✓ closed | medium | 2026-12-03 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tv: Gap Notes follow their stretch [in_progress]"]
    n1["bob-cli-tv.1: Follow engine, pin mover, vectors, capture, contract docs, and memory [closed]"]
    n2["bob-cli-tv.2: bob gaps check, bob gaps note -m, and list hints [closed]"]
    n3["bob-cli-tv.3: Reconcile follows and repairs today's Gap Notes [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n1 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-tv.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md) | [bob-cli-tv.1](bob-cli-tv.1.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.2/README.md) | [bob-cli-tv.2](bob-cli-tv.2.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.3/README.md) | [bob-cli-tv.3](bob-cli-tv.3.md) | 1 |
| [bbugyi200.athena.bob-cli-tv.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.land/README.md) | [bob-cli-tv](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`dad9132`](https://github.com/bobs-org/bob-cli/commit/dad9132916866c1991a032d7d24fd76db890b7cd) | feat(gap-notes): Gap Notes follow their stretch (follow-core) | [bob-cli-tv.1](bob-cli-tv.1.md) | 2026-12-03 14:51:11 EST |
| bob-cli | [`00dae03`](https://github.com/bobs-org/bob-cli/commit/00dae03b32ed2131b79a73409466a6b0bb00828b) | feat(task-reconcile): follow and repair Gap Notes | [bob-cli-tv.3](bob-cli-tv.3.md) | 2026-12-03 15:30:32 EST |
| bob-cli | [`19fa609`](https://github.com/bobs-org/bob-cli/commit/19fa60964e03d716818c6d8174dff3fe9073713e) | feat(gaps): add range diagnostics and note moves | [bob-cli-tv.2](bob-cli-tv.2.md) | 2026-12-03 15:42:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tv.1][1] | epic context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-tv.1/README.md

<!-- sase:referenced-by:end -->
