# Bead: bob-cli-ts — Album editions: \`bob ref create\` compiles every record into one beautiful reading PDF

[Bead Pages](../README.md) / bob-cli-ts

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ji](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ji.md) · **Assignee:** `bob-cli-ts.land`
**Created:** 2026-12-03 10:56:53 EST
**Plan:** [202612/album\_reading\_editions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/album_reading_editions.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_reading_editions.md

<!-- sase:links:end -->

## Description

`bob ref create <album>` files one dated reference edition whose PDF prints every record of the album (masthead, contents, grouped record cards with all fields and authored bodies) in the album's own index order. The create fails closed instead of shipping a short or clipped PDF. Along the way, every note snapshot stops silently clipping tall callouts and embeds.

## Notes

[2026-12-03T18:43:02Z · bob-cli-tt.land] DISCOVERED ISSUE: bob-cli-tt.2 PROPOSED FOLLOW-UP note #1 reports serializer_matches_the_hand_authored_complete_contract failing on clean HEAD. Land audit at 617149f8 traces the two mismatching metadata fields to bob-cli-ts.1 commit f8f88e6e: contract_view now uses Snapshot-Contract and Snapshot-Contract · Dec 3, 2026, while the golden writes those unescaped. serialize.rs render_inlines/escape_text escapes every ASCII punctuation character, so the expected display-title needs Snapshot\-Contract and footer also needs escaped hyphen and comma. The callout shape hunk in 617149f8 is separate and correct. This is remaining album-epic work, not a new task or bob-cli-tt blocker; please refresh only the stale metadata expectations and verify the contract test.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ts.1](bob-cli-ts.1.md) | Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.2](bob-cli-ts.2.md) | Album edition model: membership, grouping, typed fields, chrome removal | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.3](bob-cli-ts.3.md) | Print profile: album edition typography in note.lua and note.tex | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.4](bob-cli-ts.4.md) | Album edition projection: classify, build the view, serialize the contract | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.5](bob-cli-ts.5.md) | Create integration: coverage check, dry run, -S groups, summary, docs, gate | ✓ closed | medium | 2026-12-03 | 1 | 1 |
| [bob-cli-ts.6](bob-cli-ts.6.md) | Acceptance: render every live album and regenerate the SASE Blog Zettel edition | ◐ in_progress | small | 2026-12-03 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ts: Album editions: `bob ref create` compiles every record into one beautiful reading PDF [in_progress]"]
    n1["bob-cli-ts.1: Snapshot engine: breakable boxes, escapes, clip tripwire, clean footer [closed]"]
    n2["bob-cli-ts.2: Album edition model: membership, grouping, typed fields, chrome removal [closed]"]
    n3["bob-cli-ts.3: Print profile: album edition typography in note.lua and note.tex [closed]"]
    n4["bob-cli-ts.4: Album edition projection: classify, build the view, serialize the contract [closed]"]
    n5["bob-cli-ts.5: Create integration: coverage check, dry run, -S groups, summary, docs, gate [closed]"]
    n6["bob-cli-ts.6: Acceptance: render every live album and regenerate the SASE Blog Zettel edition [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ts.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ts.1.md) | [bob-cli-ts.1](bob-cli-ts.1.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.2/README.md) | [bob-cli-ts.2](bob-cli-ts.2.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md) | [bob-cli-ts.3](bob-cli-ts.3.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.4/README.md) | [bob-cli-ts.4](bob-cli-ts.4.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.5/README.md) | [bob-cli-ts.5](bob-cli-ts.5.md) | 1 |
| [bbugyi200.athena.bob-cli-ts.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.6/README.md) | [bob-cli-ts.6](bob-cli-ts.6.md) | 0 |
| [bbugyi200.athena.bob-cli-ts.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.land/README.md) | [bob-cli-ts](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`d467a4c`](https://github.com/bobs-org/bob-cli/commit/d467a4c4777f86a8e526f8aaa5db96ef40bef305) | feat(albums): add engine-neutral album edition model | [bob-cli-ts.2](bob-cli-ts.2.md) | 2026-12-03 11:37:58 EST |
| bob-cli | [`f8f88e6`](https://github.com/bobs-org/bob-cli/commit/f8f88e6e1c135fcabb64bf65cede20e1246b5a66) | fix(note-snapshot): harden print rendering | [bob-cli-ts.1](bob-cli-ts.1.md) | 2026-12-03 11:54:42 EST |
| bob-cli | [`8ac1c66`](https://github.com/bobs-org/bob-cli/commit/8ac1c66323f3d4c93f0ff57a5d102b027a7392c6) | feat(note-snapshot): album edition typography in print profile | [bob-cli-ts.3](bob-cli-ts.3.md) | 2026-12-03 12:51:27 EST |
| bob-cli | [`3eb3e17`](https://github.com/bobs-org/bob-cli/commit/3eb3e17e455799cd2a684317bf84d7887b80494c) | feat(note-snapshot): project album and record editions | [bob-cli-ts.4](bob-cli-ts.4.md) | 2026-12-03 14:26:34 EST |
| bob-cli | [`4a36fbf`](https://github.com/bobs-org/bob-cli/commit/4a36fbfe9fa3e042268f0377d7046128a91d50a5) | feat(highlights): wire album create integration through create and overwrite | [bob-cli-ts.5](bob-cli-ts.5.md) | 2026-12-03 15:32:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ts.3][1] | need epic scope and plan | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ts.3/README.md

<!-- sase:referenced-by:end -->
