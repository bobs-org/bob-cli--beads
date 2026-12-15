# Bead: bob-cli-ml — Album-level emoji: album.set emoji field and Emoji Slot in the Schema Card details stage

[Bead Pages](../README.md) / bob-cli-ml

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-mf.land` · **Size:** large
**Created:** 2026-11-17 04:53:20 EST

## Description

Proposed by bob-cli-mf.10 (note #5), triaged by the bob-cli-mf land agent.

Epic bob-cli-mf (plan:202611/schema_editor_arrange_and_emoji.md) gave every album choice
and bank category emoji prompt a searchable Emoji Slot, backed by the bob-emoji api v1 and
the shared 242f/242g Emoji Slot fragments in bob-ledger-tools. Album-level emoji was an
explicit Non-goal: `bob albums update`'s `album.set` op has no `emoji` field today, so
the Album Schema Card cannot set or change the album's own icon. The header title
(`🗃️ Zettel`) comes from the album note itself.

Proposal: add an `emoji` key to `album.set` in bob-cli (src/native/albums/), with
`split_icon`-compatible storage, an inverse op, and docs/records.md plus json-outputs
updates. Then wire the shared Emoji Slot into the Album details stage of the Schema
Card. Bob must stay the only writer, and the save stays one guarded envelope. Coordinate
the CLI contract change with the bob-plugins Album Schema Card (docs/albums.md).

---

\## Feature proposal

Add an emoji field to bob albums update album.set (with inverse op and docs) and use the shared Emoji Slot for the album's own icon in the Album Schema Card details stage.

Epic bob-cli-mf listed album-level emoji as a Non-goal and forbade bob-cli writer changes; it needs a new CLI contract field first.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ml: Album-level emoji: album.set emoji field and Emoji Slot in the Schema Card details stage [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-mf.land][1] | Confirm ready status after update | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-mf.land/README.md

<!-- sase:referenced-by:end -->
