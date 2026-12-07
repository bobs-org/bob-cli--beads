# Bead: bob-cli-v5 — Subtrack authoring in the album Schema Card

[Bead Pages](../README.md) / bob-cli-v5

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.land`
**Created:** 2026-12-06 14:46:14 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/subtrack_schema_card.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md

<!-- sase:links:end -->

## Description

Bryan can create, nest, lift, reparent, reorder, and remove album subtracks from the album Schema Card (`=`) by keyboard or pointer, every preview names exactly the pages that will change, each gesture saves as one commit with an exact undo, and track pages follow the outline on disk.

## Notes

[2026-12-07T01:08:17Z · bob-cli-v3.land] DISCOVERED ISSUE: bob-plugins scripts/test-ledger-tools-choice-pickers.cjs 'Parent action and p key open a Move stage whose pick keeps the stage and previews' fails on plugin master 88a99c7a (bob-cli-v3 land agent, 2026-12-07): test line 355 expects 'Parent' but gets 'Parent…  p'. The test file last changed 2026-12-05 (e7a32914). The Parent action it asserts on was reworked by this epic's v5.3 (55df8bf8), v5.5 (faf4b1a6), and v5.6 (164ed2b1). bob-cli-v3.4 #1 and bob-cli-v3.5 #1 saw it on their clean bases after 55df8bf8, and bob-cli-v5.7 #2 already proposed this fix. Recorded here so the v5 land agent owns it.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-v5.1](bob-cli-v5.1.md) | Truthful tracks consequence and outline-aware walk replans in bob | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.10](bob-cli-v5.10.md) | Real-Obsidian acceptance, docs coherence, and the usability check | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.2](bob-cli-v5.2.md) | DOM-free choice tree, bob-semantics replay, and declared-order compiler | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.3](bob-cli-v5.3.md) | Sibling-scoped arrangement and declared-order writes in the Schema Card | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-v5.4](bob-cli-v5.4.md) | Quiet outline painting for nested Choices fields | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.5](bob-cli-v5.5.md) | One rebuilt, keyboard-first Parent picker widget | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.6](bob-cli-v5.6.md) | Add subtrack and the Parent row in add and edit stages | ✓ closed | medium | 2026-12-06 | 1 | 2 |
| [bob-cli-v5.7](bob-cli-v5.7.md) | Nest, lift, and remove-and-lift as pending structure edits | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.8](bob-cli-v5.8.md) | Depth-aware pointer drag with an honest drop caret | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-v5.9](bob-cli-v5.9.md) | Track Card entry, post-apply track sync, and the Tracks cabinet ghost | ✓ closed | medium | 2026-12-06 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v5: Subtrack authoring in the album Schema Card [in_progress]"]
    n1["bob-cli-v5.1: Truthful tracks consequence and outline-aware walk replans in bob [closed]"]
    n2["bob-cli-v5.10: Real-Obsidian acceptance, docs coherence, and the usability check [closed]"]
    n3["bob-cli-v5.2: DOM-free choice tree, bob-semantics replay, and declared-order compiler [closed]"]
    n4["bob-cli-v5.3: Sibling-scoped arrangement and declared-order writes in the Schema Card [closed]"]
    n5["bob-cli-v5.4: Quiet outline painting for nested Choices fields [closed]"]
    n6["bob-cli-v5.5: One rebuilt, keyboard-first Parent picker widget [closed]"]
    n7["bob-cli-v5.6: Add subtrack and the Parent row in add and edit stages [closed]"]
    n8["bob-cli-v5.7: Nest, lift, and remove-and-lift as pending structure edits [closed]"]
    n9["bob-cli-v5.8: Depth-aware pointer drag with an honest drop caret [closed]"]
    n10["bob-cli-v5.9: Track Card entry, post-apply track sync, and the Tracks cabinet ghost [closed]"]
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
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n8 -.-> n9
    n9 -.-> n10
    n10 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.1/README.md) | [bob-cli-v5.1](bob-cli-v5.1.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.10/README.md) | [bob-cli-v5.10](bob-cli-v5.10.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.2/README.md) | [bob-cli-v5.2](bob-cli-v5.2.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-v5.3.md) | [bob-cli-v5.3](bob-cli-v5.3.md) | 2 |
| [bbugyi200.athena.bob-cli-v5.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.4/README.md) | [bob-cli-v5.4](bob-cli-v5.4.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.5/README.md) | [bob-cli-v5.5](bob-cli-v5.5.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.6/README.md) | [bob-cli-v5.6](bob-cli-v5.6.md) | 2 |
| [bbugyi200.athena.bob-cli-v5.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.7/README.md) | [bob-cli-v5.7](bob-cli-v5.7.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.8/README.md) | [bob-cli-v5.8](bob-cli-v5.8.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.9/README.md) | [bob-cli-v5.9](bob-cli-v5.9.md) | 1 |
| [bbugyi200.athena.bob-cli-v5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.land/README.md) | [bob-cli-v5](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cf7e183`](https://github.com/bobs-org/bob-plugins/commit/cf7e183e662b28588e961851f6e964681c4f119b) | feat(ledger-tools): add DOM-free choice tree compiler | [bob-cli-v5.2](bob-cli-v5.2.md) | 2026-12-06 15:12:39 EST |
| bob-plugins | [`bob-plugins@55df8bf`](https://github.com/bobs-org/bob-plugins/commit/55df8bf8cf272476d86984aeb30229eb16da2cc0) | feat(albums): add sibling-aware schema arrangement | [bob-cli-v5.3](bob-cli-v5.3.md) | 2026-12-06 15:50:09 EST |
| bob-cli | [`034c348`](https://github.com/bobs-org/bob-cli/commit/034c348cf7f2d590ba4bf608dd4ac58229172d0d) | feat(albums): truthful track consequence pages and pre-order walk replans | [bob-cli-v5.1](bob-cli-v5.1.md) | 2026-12-06 15:50:21 EST |
| bob-plugins | [`bob-plugins@7416cbf`](https://github.com/bobs-org/bob-plugins/commit/7416cbfd5d0e99103fd268d84341a2add144ebc4) | fix(bob-ledger-tools): verify album track moves before undo | [bob-cli-v5.3](bob-cli-v5.3.md) | 2026-12-06 16:22:08 EST |
| bob-plugins | [`bob-plugins@792706e`](https://github.com/bobs-org/bob-plugins/commit/792706e2ec38b505bdcbd9e9532a0f79d8741565) | feat(albums): paint nested Schema Card choices as a quiet outline | [bob-cli-v5.4](bob-cli-v5.4.md) | 2026-12-06 17:06:58 EST |
| bob-plugins | [`bob-plugins@faf4b1a`](https://github.com/bobs-org/bob-plugins/commit/faf4b1a68ee3ef3b9f67b6bc10f8f126cb56a2e5) | feat(albums): rebuild Parent picker as keyboard-first Move combobox | [bob-cli-v5.5](bob-cli-v5.5.md) | 2026-12-06 17:40:41 EST |
| bob-cli | [`33e1add`](https://github.com/bobs-org/bob-cli/commit/33e1add3904a4122f3d91887cdc2f21ecc3bd123) | docs(memory): record subtrack card and parent decisions | [bob-cli-v5.6](bob-cli-v5.6.md) | 2026-12-06 18:47:10 EST |
| bob-plugins | [`bob-plugins@164ed2b`](https://github.com/bobs-org/bob-plugins/commit/164ed2b19892f52bbf0ca2104987b8d097d2015d) | feat(album-schema): add inline subtrack stages and parent editing | [bob-cli-v5.6](bob-cli-v5.6.md) | 2026-12-06 18:47:42 EST |
| bob-plugins | [`bob-plugins@88a99c7`](https://github.com/bobs-org/bob-plugins/commit/88a99c7ad4432419a0118bdd2d69c4370cdc99a5) | feat(album-schema): nest, lift, and remove-and-lift as pending structure edits | [bob-cli-v5.7](bob-cli-v5.7.md) | 2026-12-06 19:21:03 EST |
| bob-plugins | [`bob-plugins@5ba2c58`](https://github.com/bobs-org/bob-plugins/commit/5ba2c580e31e519158744f002e61651221c3bb53) | feat(album-schema): depth-aware pointer drag with an honest drop caret | [bob-cli-v5.8](bob-cli-v5.8.md) | 2026-12-06 19:55:18 EST |
| bob-plugins | [`bob-plugins@2570b7e`](https://github.com/bobs-org/bob-plugins/commit/2570b7ecf189835a2ba9e160e5ad6afa12a9ca86) | feat(album): complete Track Card schema follow-through | [bob-cli-v5.9](bob-cli-v5.9.md) | 2026-12-06 20:31:23 EST |
| bob-plugins | [`bob-plugins@ee433e9`](https://github.com/bobs-org/bob-plugins/commit/ee433e984e972be3a2131045cc561b845f905ec1) | test(albums): walk subtrack authoring in the Schema Card e2e | [bob-cli-v5.10](bob-cli-v5.10.md) | 2026-12-06 21:40:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.1][1] | Need epic plan context | 1 |
| read-by | [agent:bob-cli-v5.2][2] | Need parent epic plan and phase graph | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.2/README.md

<!-- sase:referenced-by:end -->
