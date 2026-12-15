# Bead: bob-cli-wi — Resolve +stem record refs to records created earlier in the same capture draft

[Bead Pages](../README.md) / bob-cli-wi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.land.md) · **Size:** large
**Created:** 2026-12-09 19:20:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-wc][1] | Extends this epic's exact-or-refuse +stem resolution (A8) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Let a `+stem` record ref in a capture draft resolve to a record created earlier in the same draft (draft-local targets), so one bulk capture can create two sibling records and link them. Today bob-cli resolves `+stem` exact-or-refuse against one album FolderIndex snapshot and a ref to a same-draft record refuses as `record_ref_unknown` (src/native/capture_language/record_ref.rs, plan adjustment A8). Needs batch-overlay resolution, the record_ref completion list to offer staged creates, dry-run/commit byte parity, and a decision on title/stem stability for not-yet-written records. Listed as follow-up #4 in plan:202612/record_ref_plus_and_sections.md; filed by the bob-cli-wc land agent.


bob-cli-wc's shared token contract (A8) explicitly makes same-draft refs unknown to keep resolution to one on-disk snapshot; extending it changes the resolution model and was deferred out of the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wi: Resolve +stem record refs to records created earlier in the same capture draft [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land][1] | Confirm prior root landing outcome still stands | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md

<!-- sase:referenced-by:end -->
