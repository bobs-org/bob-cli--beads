# Bead: bob-cli-sv — Reading-view LINKS/LINKED FROM and BLOCKS chips never decorate in real Obsidian

[Bead Pages](../README.md) / bob-cli-sv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-sq.land` · **Size:** large
**Created:** 2026-12-01 18:24:44 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-sq][1] | Found by bob-cli-sq.6 link-marks; its quiet Reading label is wired into 281/282 and shows once these chips decorate |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-sq/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/281-plugin-blocks-render.js renderBlocksChipsIn and 282-plugin-relation-render.js renderRelationChipsIn (bob-plugins)`

Proposed by bob-cli-sq.6 (link-marks phase, note #2 PROPOSED FOLLOW-UP); triaged by the bob-cli-sq land agent.

Repro (real Obsidian, athena, scratch vault, bob-plugins b3c3bfc3 baseline before link-marks and again at 38f5880c):
1. Open a note with a `#task` block that has a `🪢 **LINKED FROM:** …` (or `**LINKS:**`) line and a `🧱 **BLOCKS:** …` line.
2. Switch to Reading view.
3. The LINKS/LINKED FROM and BLOCKS rows render as raw Markdown with no chips. The async post-processors `renderRelationChipsIn` (`plugins/bob-ledger-tools/src/282-plugin-relation-render.js`) and `renderBlocksChipsIn` (`281-plugin-blocks-render.js`) build a chip model that has chips, but the live render never reaches `relationDecorateReadingRow` / `blocksDecorateReadingRow`.
4. Calling `renderRelationChipsIn` by hand from DevTools on the same section element does decorate it, so the model is fine and the failure is in the async post-processor path (likely the section element/context is stale or detached by the time the async model resolves).
5. The synchronous Depends-On renderer (`280-plugin-dependency-render.js`) works, and its rows show the link-marks Reading label today.

Root cause not pinned down yet.


Reading view shows raw LINKS/LINKED FROM/BLOCKS bytes instead of chips, so relation and blocks rows look unlike Live Preview and miss the task-anatomy quiet label that bob-cli-sq wired into 281/282. Live Preview is unaffected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-sv: Reading-view LINKS/LINKED FROM and BLOCKS chips never decorate in real Obsidian [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.grk][1] | Verify next-tier product-bug beads for ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md

<!-- sase:referenced-by:end -->
