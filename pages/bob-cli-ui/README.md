# Bead: bob-cli-ui — Tree-note metadata handler resolves every parent even when the edited node is unchanged

[Bead Pages](../README.md) / bob-cli-ui

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.19.3.1.land/README.md) · **Size:** medium
**Created:** 2026-12-04 16:03:09 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-s9.19.4][1] | The tree-index handler is distinct from the downstream cabinet refresh scheduling but changes must coexist |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-s9/bob-cli-s9.19.4.md

<!-- sase:links:end -->

## Description

On bob-plugins 9ff8e387, navGroupsTreeHandleChanged replaces one node then unconditionally calls navGroupsTreeResolveParents(tables.nodes, ...) before comparing the settled node signature. An irrelevant content/metadata event therefore resolves every tree parent even when the generation stays unchanged. The handler comes from 9317ce32d (bob-cli-ra.1, 2026-11-27), before the burst epic. Independent reproduction reused makeHarness/areaNote/proseNote/warm from scripts/test-ledger-tools-cabinets-prose.cjs: root plus 250 prose children, warm once, wrap navGroupsTreeResolveLink, invoke 10 unchanged n0.md updates. Result: 2500 link resolutions; generation stayed 0. Add a safe relevance check or incremental parent resolution that preserves ambiguous links, reparenting, rename/delete effects, cycles, rings and tours; compare results to cold rebuilds. Do not simply return early in cases where resolving the changed node can affect other nodes. Related bob-cli-s9.19.4 handles cabinet callbacks and shared delayed rebuild scheduling; its approved scope does not fix this direct metadata handler. Changes must coexist with that phase without making this task a dependency of it. Prior CPU stacks name this handler but no per-subsystem matched Long Task count is available.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/296i-plugin-nav-groups-tree-index.js: navGroupsTreeHandleChanged (lines 468-504)`

Reuse the cabinets-prose test harness with one root and 250 prose children. warm(plugin), count navGroupsTreeResolveLink calls, then call navGroupsTreeHandleChanged for n0.md ten times with its unchanged cache. On 9ff8e387 there are 2500 resolutions and no generation change.

Every irrelevant metadata update can traverse the whole tree during cold indexing and normal editing, on the Obsidian main thread.

## References

- file:explicit:15575a3da72589300a9ef251
- file:explicit:1dfd12d27b10852c22f8000f

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ui: Tree-note metadata handler resolves every parent even when the edited node is unchanged [ready]"]
```
