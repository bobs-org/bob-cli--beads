# Bead: bob-cli-up — Printed outlines: album, track, and record PDFs that read like the album

[Bead Pages](../README.md) / bob-cli-up

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.hu](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.hu.md) · **Assignee:** `bob-cli-up.land`
**Created:** 2026-12-05 18:29:40 EST
**Plan:** [202612/printed\_outlines.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/printed_outlines.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/printed_outlines.md

<!-- sase:links:end -->

## Description

`bob ref create` prints an album's choice outline as the book's structure and its descriptions as the book's voice. Album editions nest sections with depth-aware typography, an indented Contents with one-line abstracts, and a Key that defines every described chip. `-S` selects whole subtrees. Track pages print as track editions: the chapter typeset from source records, with the choice description as its dek. Record editions print again, and their kicker names the record's place in the outline. Undescribed flat editions keep today's projected bytes.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-up.1](bob-cli-up.1.md) | Record editions print again: emit the record's own destination | ✓ closed | small | 2026-12-05 | 1 | 1 |
| [bob-cli-up.2](bob-cli-up.2.md) | Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and subtree \`-S\` | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-up.3](bob-cli-up.3.md) | Described print: styled ledes, Contents abstracts and rule, and the Key | ✓ closed | medium | 2026-12-05 | 1 | 1 |
| [bob-cli-up.4](bob-cli-up.4.md) | Track editions: \`bob ref create \<track\>\` prints the chapter from source records | ✓ closed | medium | 2026-12-05 | 1 | 2 |
| [bob-cli-up.5](bob-cli-up.5.md) | Acceptance: real renders on a scratch vault, visual review, and hand-off | ◐ in_progress | small | 2026-12-05 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-up: Printed outlines: album, track, and record PDFs that read like the album [in_progress]"]
    n1["bob-cli-up.1: Record editions print again: emit the record's own destination [closed]"]
    n2["bob-cli-up.2: Nested print: depth-aware openers, records, Contents, bookmarks, kickers, and subtree `-S` [closed]"]
    n3["bob-cli-up.3: Described print: styled ledes, Contents abstracts and rule, and the Key [closed]"]
    n4["bob-cli-up.4: Track editions: `bob ref create &lt;track&gt;` prints the chapter from source records [closed]"]
    n5["bob-cli-up.5: Acceptance: real renders on a scratch vault, visual review, and hand-off [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-up.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.1/README.md) | [bob-cli-up.1](bob-cli-up.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.2/README.md) | [bob-cli-up.2](bob-cli-up.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md) | [bob-cli-up.3](bob-cli-up.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-up.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-up.4.md) | [bob-cli-up.4](bob-cli-up.4.md) | 2 |
| [bbugyi200.apollo.bob-cli-up.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.5/README.md) | [bob-cli-up.5](bob-cli-up.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-up.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.land/README.md) | [bob-cli-up](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`bb73311`](https://github.com/bobs-org/bob-cli/commit/bb73311435744b653628355b48f88dbc71aebf6a) | fix(ref): emit record edition destination anchors | [bob-cli-up.1](bob-cli-up.1.md) | 2026-12-05 18:46:54 EST |
| bob-cli | [`79ab753`](https://github.com/bobs-org/bob-cli/commit/79ab75399086c2c0ca7394017b17942d5eca4ac7) | feat(ref): print nested album editions with depth-aware outlines | [bob-cli-up.2](bob-cli-up.2.md) | 2026-12-05 20:43:27 EST |
| bob-cli | [`911d146`](https://github.com/bobs-org/bob-cli/commit/911d146bd87523fd0eced8e0a1b4ca2fb35afa95) | feat(highlights): described print editions for album and record notes | [bob-cli-up.3](bob-cli-up.3.md) | 2026-12-05 23:13:38 EST |
| bob-cli | [`3d3a418`](https://github.com/bobs-org/bob-cli/commit/3d3a4183c95899b68f62e42826b60e37420e4e53) | feat(refs)!: add source-based track editions | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 00:33:20 EST |
| bob-cli | [`11b31ee`](https://github.com/bobs-org/bob-cli/commit/11b31ee1c815187837e9ddca7220998a9e9e699c) | test(refs): align track dry-run place count | [bob-cli-up.4](bob-cli-up.4.md) | 2026-12-06 01:39:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-up.3][1] | epic status and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-up.3/README.md

<!-- sase:referenced-by:end -->
