# Bead: bob-cli-a5 — Coalesce relation-index publishes and memoize the task memo

[Bead Pages](../README.md) / bob-cli-a5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12h](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.12h.md) · **Size:** medium
**Created:** 2026-10-20 13:20:28 EDT · **Closed:** 2026-10-26 15:33:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a2][1] | follow-up to the a2.8 relation index: coalesce its per-event publishes |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a2/README.md

<!-- sase:links:end -->

## Description

Coalesce event-driven relation-index publishes and memoize the task memo in bob-ledger-tools.

Root cause: every vault or metadata event runs a full publishRelationIndex(), which copies the records Map, rebuilds relationIndexTaskMemo() over every Tasks task, and walks all edges. A post-layout metadata re-index storm (Obsidian upgrade, cache rebuild, large git pull) therefore costs O(events x (records + tasks)) of main-thread work. Coalesce event-driven publishes (e.g. debounce to one publish per microtask/idle turn) and memoize the task memo across publishes within a turn.

---

\## Feature proposal

Coalesce event-driven relation-index publishes and memoize the task memo in bob-ledger-tools.

Root cause: every vault or metadata event runs a full publishRelationIndex(), which copies the records Map, rebuilds relationIndexTaskMemo() over every Tasks task, and walks all edges. A post-layout metadata re-index storm (Obsidian upgrade, cache rebuild, large git pull) therefore costs O(events x (records + tasks)) of main-thread work. Coalesce event-driven publishes (e.g. debounce to one publish per microtask/idle turn) and memoize the task memo across publishes within a turn.


The approved OOM-fix plan scoped the change to stopping the startup crash (layout-ready listener registration, Markdown-only reads, unload guard). Publish coalescing is a separate main-thread performance change with its own regression risk, not needed to stop the crash, so it was left out of the fix.

## Notes

[2026-10-26T19:33:31Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land] Resolved by batch-14 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.5 (bob-plugins 7756f51). Event-driven relation-index publishes now schedule one microtask rebuild (scheduleRelationIndexPublish); api.relationIndex v1 reads (generation, ready, outgoing, incoming, labelSuggestions) and relationLabels.rows flush a pending publish so reads never see stale state; the Tasks task memo is reused within the turn. Tests: storm regression (40 metadata events -> 1 publish, 1 memo build, 1 onChange) and read-after-event freshness in scripts/test-ledger-tools-relation-index.cjs. Cost: synthetic 40-file index 27.6 ms uncoalesced vs 0.58 ms + 1.43 ms coalesced; vault-copy storm 196.96 ms -> 140.79 ms. Lander: full npm test 3814/3814 and validate green on master 35bda67; bob-ledger-tools re-synced from master with scheduleRelationIndexPublish present in the vault copy, 0 drift. Known limitation: distinct async turns (scan chunks, target reads) still publish separately; in-app renderer cost was not measured.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-a5: Coalesce relation-index publishes and memoize the task memo [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.5][1] | Need original task evidence and remaining work for relation-index publish storms | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land][2] | Confirm the close was recorded | 2 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
