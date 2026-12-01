# Bead: bob-cli-s9.11 — Shrink reconcile's lock window and make lock waits observable

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.11` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 19:24:50 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

reconcile-lock: record lock owner and hold time on bob_sync.lock, make task reconcile plan from a snapshot outside the lock and validate its whole read set under it, and replace full jittered sleeps on lock contention with short polling up to the same deadline.

## Notes

[2026-11-30T16:19:01Z · bob-cli-s9.11] PLANNING: Verified prerequisite 2bdc8265/9c300684 is present at base 36a3ef60; reconcile still locks before scanning and uses full jittered contention sleeps. Authored and validated a four-phase child epic covering shared owner/timing guards, complete captured planner inputs, shortened lock scope and polling/JSON/tick integration, and correctness/docs/performance acceptance. No implementation changes this turn. The child epic land agent will verify completion of bob-cli-s9.11; no ancestor closure is authorized. epic-symbols audit found no entries.

[2026-12-01T00:25:19Z · bob-cli-s9.11.1.land] Phase reconcile-lock complete via child epic bob-cli-s9.11.1. Owner/held-for diagnostics emit from waiting production callers; reconcile plans from a complete captured snapshot outside the lock and validates the full membership union under it; lock contention polls the pending acquisition within the jitter window while other retryables sleep and replan. just check passed after the remaining-work tale. epic-symbols empty for bob-cli-s9.11; justfile has no symvision recipe. Leave parent epic bob-cli-s9 and plan 202611/bob_obsidian_mac_latency.md open.

## Dependencies

- **Blocks:** [bob-cli-s9.12](bob-cli-s9.12.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.5](bob-cli-s9.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.11.md) | [bob-cli-s9.11](bob-cli-s9.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
