# Bead: bob-cli-uh — Task-wikilink live metadata edits rebuild the entire basename index for unchanged paths

[Bead Pages](../README.md) / bob-cli-uh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.land/README.md) · **Size:** medium
**Created:** 2026-12-04 16:03:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kn][1] | Both touch basename membership; uh covers repeated live edits, kn the single cold-build endBatch tail |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kn/README.md

<!-- sase:links:end -->

## Description

On bob-plugins 9ff8e387, TaskWikilinkIndex.attachLiveUpdates sends every metadata changed event directly to ingestNote. That always calls markBasenameDirty -> rebuildBasename -> buildBasenameIndex over every indexed path, including text-only changes to an already indexed note. git blame attributes the path to 4ef761a6e (2026-10-30), before this epic. Independent harness reproduction: seed 6,500 notes in beginBatch/endBatch, wrap rebuildBasename to count calls and entries.size, attach a fake metadata emitter, and fire 100 changed events for existing paths. Result: 100 rebuilds and 650,000 paths visited. The prior cold-index CPU diagnosis also includes this stack, but does not quantify its individual Long Task share. Fix by keeping basename membership unchanged for content-only updates and maintaining or batching add/remove/rename membership safely. Preserve collision resolution, archive locators, picker freshness, emit semantics and teardown. Add operation-count tests for existing-path changes and membership/collision changes. bob-cli-kn is related but targets the single final cold-build tail, not live event repetition. Do not assume fixing this alone satisfies the burst epic's matched acceptance.

---

\## Bug

- **Location:** `bob-plugins plugins/block-id-prompt/src/036-task-wikilink-index.js: attachLiveUpdates / ingestNote / markBasenameDirty / rebuildBasename`

Using scripts/block-id-prompt-harness.cjs helpers.TaskWikilinkIndex, seed 6500 notes inside beginBatch/endBatch, count rebuildBasename calls, attachLiveUpdates to a fake metadataCache.on, and fire 100 changed callbacks for existing paths. On 9ff8e387 this makes 100 full rebuilds (650000 path visits).

Cold indexing and ordinary content edits repeatedly perform O(all notes) basename work even though the path set did not change.

## References

- file:explicit:15575a3da72589300a9ef251
- file:explicit:1dfd12d27b10852c22f8000f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uh: Task-wikilink live metadata edits rebuild the entire basename index for unchanged paths [ready]"]
```
