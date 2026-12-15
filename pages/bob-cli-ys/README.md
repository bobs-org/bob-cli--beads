# Bead: bob-cli-ys — Capture or relate cancel of a ^prj stamps its residents with the settle run's clock, not the draft minute

[Bead Pages](../README.md) / bob-cli-ys

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) · **Size:** small
**Created:** 2026-12-15 09:06:52 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-yh][1] | Same post-commit lifecycle settle after a capture/relate cancel of a ^prj; a fix threading the draft clock into that settle will touch the code yh fixes |
| related | [bead:bob-cli-yr][2] | Rust twin: both fix one clock per multi-row close gesture (decisions:task-log-entries-are-stamped-at-write) |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yh/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-yr/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-y6.10.1.3 (PROPOSED FOLLOW-UP note #2), recorded as bob-cli-y6 DISCOVERED ISSUE #6 (the Rust twin of #3), triaged by the bob-cli-y6 land agent.

---

\## Bug

- **Location:** `src/native/projects/sync_engine.rs (current_datetime_for_tick_boundary in the post-commit lifecycle settle)`

Cancel a `^prj` task from capture with a cancel label (or `bob task relate` cancel). The capture draft stamps the `^prj` line's `[cancelled::]`/`[closed_at::]` from the draft clock, but the post-commit lifecycle settle that cascades the cancel to the project's residents re-samples the clock in `src/native/projects/sync_engine.rs` (`bob_env::current_datetime_for_tick_boundary`, e.g. lines ~1403/1484/1822/1918). Across a minute boundary the `^prj` and its residents get different `closed_at` minutes (their Cancel Log stamps already split this way before bob-cli-y6). `bob projects cancel` itself is correct: one minute for the `^prj`, every resident, and every Cancel Log entry (tests/cli/projects/cancel_reopen.rs). docs/task-instants.md Rollout currently documents the settle run's own minute.

Fix: thread the draft `now` into the immediate settle on the label path so it matches decisions:project-cancel-takes-its-work; later projects sync / vault-maintenance cascades of a `^prj` cancelled in Obsidian keep their own run minute.


Low: across a minute boundary a ^prj and the residents it takes show different close minutes and Cancel Log stamps.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ys: Capture or relate cancel of a ^prj stamps its residents with the settle run's clock, not the draft minute [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.land][1] | Check which related links landed after a timed-out batch | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
