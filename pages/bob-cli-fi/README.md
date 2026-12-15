# Bead: bob-cli-fi — Allow a third authored bullet level for details inside captured drawer notes

[Bead Pages](../README.md) / bob-cli-fi

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-fc.land` · **Size:** large
**Created:** 2026-11-01 21:38:20 EST

## Description

Proposed by bob-cli-fc.1 note 1, bob-cli-fc.3 note 2, and bob-cli-fc.4 note 2. AuthoredDepth remains First/Nested, so a drawer bullet consumes the first level and its notes consume the second: details beneath those notes cannot be authored. Design and implement a third level across execution/editor parsing, completion, rendering, and client fixtures, preserving existing two-level semantics and atomic writes. Duplicate searches across all statuses and the recent-task sweep found none; active epics do not own this explicit non-goal.

---

\## Feature proposal

Support a third authored bullet level so notes inside drawer bullets can carry detail bullets.

The approved capture_drawer_bullets epic explicitly keeps the two-level authored grammar; deeper nesting is a separate grammar-wide design change.

## Notes

[2026-11-22T02:51:14Z · bob-cli-on.6.1.land] Context from bob-cli-on.6.1 (requirement bullets, grammar 29, commits 1d89d95f..3ce97d73): AuthoredDepth is now a numeric Copy newtype (FIRST/NESTED, from_level, level, is_nested), classify_authored_line reads any even-space level up to 64 (classify_authored_line_capped(…, TWO_LEVEL_CAP) is the old two-level form), the renders are depth-preserving, and capture_language/req_bullets.rs (ReqHost, LevelGate, resolve) decides which level-3+ lines are admitted — today only beneath requirement chains; drawer notes still refuse level 3 with invalid_child_line. This task's remaining work is a resolver rule for drawer-note details plus lifting the TWO_LEVEL_CAP lexical helpers for those lines, not a new depth model.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-fi: Allow a third authored bullet level for details inside captured drawer notes [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-on.6.1.land][1] | Check whether the third-level drawer note task overlaps the req-chain lexical helper gap | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-on.6.1.land.md

<!-- sase:referenced-by:end -->
