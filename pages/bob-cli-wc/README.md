# Bead: bob-cli-wc — Record refs as +stem (alias ,), record section bullets, and the Links cabinet

[Bead Pages](../README.md) / bob-cli-wc

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.land`
**Created:** 2026-12-09 12:07:36 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_ref_plus_and_sections.md][1] | derived from the plan's `bead_id:` frontmatter field |
| supersedes | [bead:bob-cli-w9][2] | Record refs respelled +stem (alias ,); # keeps record sections; cabinet phases carried over |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-w9/README.md

<!-- sase:links:end -->

## Description

In capture, `+` plus a few letters on a record note links a sibling record in the same album (`,` types the `+`), and the record stores an ordinary titled wikilink. On a record, `- #Section` (or `- /`) picks the H2 section the nested notes go under. Every record card shows its same-album outbound and inbound links in a live Links cabinet. bob-cli-w9 stays closed and is linked as superseded by this epic.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-wc.1](bob-cli-wc.1.md) | Link this epic to the superseded bob-cli-w9 | ✓ closed | xsmall | 2026-12-09 | 1 | 0 |
| [bob-cli-wc.2](bob-cli-wc.2.md) | Record Link index model (bob-plugins) | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.3](bob-cli-wc.3.md) | Links cabinet on record cards, Walk footer rename, and the chezmoi threshold | ✓ closed | large | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.4](bob-cli-wc.4.md) | +stem record refs in capture grammar (bob-cli, additive) | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.5](bob-cli-wc.5.md) | record\_ref completion, the record\_ref comma alias, and the wrong-menu fixes | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.6](bob-cli-wc.6.md) | Record H2 section bullets (absorbs bob-cli-wb) | ✓ closed | medium | 2026-12-09 | 1 | 1 |
| [bob-cli-wc.7](bob-cli-wc.7.md) | Bob Mac Capture record\_ref and record\_section rows, spans, tip, and preview | ✓ closed | medium | 2026-12-09 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wc: Record refs as +stem (alias ,), record section bullets, and the Links cabinet [in_progress]"]
    n1["bob-cli-wc.1: Link this epic to the superseded bob-cli-w9 [closed]"]
    n2["bob-cli-wc.2: Record Link index model (bob-plugins) [closed]"]
    n3["bob-cli-wc.3: Links cabinet on record cards, Walk footer rename, and the chezmoi threshold [closed]"]
    n4["bob-cli-wc.4: +stem record refs in capture grammar (bob-cli, additive) [closed]"]
    n5["bob-cli-wc.5: record_ref completion, the record_ref comma alias, and the wrong-menu fixes [closed]"]
    n6["bob-cli-wc.6: Record H2 section bullets (absorbs bob-cli-wb) [closed]"]
    n7["bob-cli-wc.7: Bob Mac Capture record_ref and record_section rows, spans, tip, and preview [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n2 -.-> n3
    n4 -.-> n5
    n5 -.-> n6
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.1/README.md) | [bob-cli-wc.1](bob-cli-wc.1.md) | 0 |
| [bbugyi200.athena.bob-cli-wc.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.2.md) | [bob-cli-wc.2](bob-cli-wc.2.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.3.md) | [bob-cli-wc.3](bob-cli-wc.3.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.4/README.md) | [bob-cli-wc.4](bob-cli-wc.4.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.5/README.md) | [bob-cli-wc.5](bob-cli-wc.5.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.6/README.md) | [bob-cli-wc.6](bob-cli-wc.6.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.7.md) | [bob-cli-wc.7](bob-cli-wc.7.md) | 1 |
| [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.land/README.md) | [bob-cli-wc](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c2b6b5e`](https://github.com/bobs-org/bob-cli/commit/c2b6b5eb0f8e615d47cf1dfb189793ad881fab0a) | docs(records): document Record Link behavior | [bob-cli-wc.2](bob-cli-wc.2.md) | 2026-12-09 12:54:55 EST |
| bob-cli | [`8be8c4b`](https://github.com/bobs-org/bob-cli/commit/8be8c4bdc7943154a58496e2abb31819f1921c59) | feat(capture): admit +stem record refs in record note text | [bob-cli-wc.4](bob-cli-wc.4.md) | 2026-12-09 13:13:45 EST |
| bob-cli | [`3f72131`](https://github.com/bobs-org/bob-cli/commit/3f72131ee3889acae36ecf7a6314e2f187ede8f3) | feat(record-links): Links cabinet, Walk footer, and record threshold | [bob-cli-wc.3](bob-cli-wc.3.md) | 2026-12-09 14:04:57 EST |
| bob-cli | [`21d00ce`](https://github.com/bobs-org/bob-cli/commit/21d00ce37be8bbcabb8579f1cd4df144a26d7660) | feat(capture): claim record\_ref for + on record note text | [bob-cli-wc.5](bob-cli-wc.5.md) | 2026-12-09 15:08:25 EST |
| bob-cli | [`309b1a0`](https://github.com/bobs-org/bob-cli/commit/309b1a0d1d67242674d6ded7c30f66499578efd8) | feat(capture)!: route record section bullets to record H2s | [bob-cli-wc.6](bob-cli-wc.6.md) | 2026-12-09 17:07:18 EST |
| bob-mac-capture | [`bob-mac-capture@e65a72d`](https://github.com/bobs-org/bob-mac-capture/commit/e65a72d0ba6e8ba6f3f310c1ec8544698d6eaeb1) | feat(mac-capture): render record\_ref lists, Links row, and comma restore | [bob-cli-wc.7](bob-cli-wc.7.md) | 2026-12-09 18:11:52 EST |
