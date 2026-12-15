# Bead: bob-cli-rh — task-link marks viewport CPU guard still flakes under the full plugin suite

[Bead Pages](../README.md) / bob-cli-rh

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-rc.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rc.land.md) · **Size:** large
**Created:** 2026-11-27 17:37:51 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-f5][1] | Same viewport timing node after the earlier CPU sampling mitigation |
| related | [bead:bob-cli-pg][2] | Distinct taskLinks timing node; compare methodology without merging scopes |
| related | [bead:bob-cli-ta][3] | Related runner or renderer; separate failure scopes identified during bob-cli-s9.15.1.8.1 landing |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f5/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pg/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ta/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-rc.1 note #1. scripts/test-ledger-tools-task-link-marks-live.cjs test "a viewport-limited build over a 1,000-line note stays fast" failed at 26.9 ms CPU in that phase full npm test and passed on its unchanged clean-base focused rerun. Landing on clean bob-plugins dca84529 independently ran this file alongside snooze vectors: all 37 viewport-file tests pass (57/58 combined, only the separately owned q5 snooze vector fails). This is distinct from bob-cli-pg taskLinks API p95 and bob-cli-f8 task-wikilink index/ranking budgets. Closed epic bob-cli-f5 note #3 already replaced wall-clock sampling with CPU warm-up and best-of samples; current lines 1176-1241 retain that mitigation. Investigate actual cost versus process-wide helper-thread/GC CPU contamination and preserve meaningful viewport and keystroke performance coverage; do not blindly raise budgets. Large because the precise cause of this post-mitigation recurrence is not established. No currently active epic causally owns this unchanged timing node.

---

\## Flake report

- **Test:** `scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast`
- **Repro:** `npm test`

Phase bob-cli-rc.1 note #1: one full-suite miss at 26.9 ms CPU, followed by a passing focused clean-base rerun. Lander control at dca84529: 37/37 tests in this file pass. The lander did not independently reproduce the failure or establish an overall fail rate; the phase reports the fail/pass pair. Existing CPU warm-up and best-of sampling are present.

## Notes

[2026-12-03T20:23:28Z · bob-cli-s9.15.1.land] bob-cli-s9.15.1 landing triage: bob-cli-s9.15.1.1 note #2 reported a task-link warm-viewport CPU guard failing once in the full suite on clean e1922019 while its isolated file passed. That matches this node. Attributed phase evidence, not a lander reproduction, so no +1 and no new task.

[2026-12-13T22:02:39Z · 1mh--code] Correction to today's +1: the failing node was scripts/test-ledger-tools-task-link-marks-live.cjs::a viewport-limited build over a 1,000-line note stays fast. It failed at 31.9 ms CPU in the full npm test run and the unchanged serial file rerun passed 37/37.

[2026-12-14T14:43:15Z · bob-cli-xs.land] Supplement from bob-cli-xs.land: bob-cli-xs.7 (note #4) saw the viewport-limited 1,000-line build fail once at 25.5 ms CPU under host load about 27, then pass 3 of 3 alone. The lander's full npm test on e0fd2b8e at load about 6 passed this test. Attributed phase evidence, so no +1.

## +1 Evidence

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-02 18:55:18 EST
> **Observed since:** 2026-12-02 17:54:58 EST
>
> Independent bob-plugins verification on 2026-12-02, Node v20.19.2: npm test failed the viewport-limited 1,000-line CPU node in 1 of 3 full-suite runs at 38.6 ms CPU versus the 25 ms limit; an isolated single-file rerun passed 37/37. The Ledger Tools source and test file were unchanged. The serial performance stage passed 44/44 in all runs. Evidence records this run and the separate stage-ranker timing flake.
>
> **References:** file:explicit:83db0e597827cefce81a1721

> **+1** by `bob-cli-uc.land` · 2026-12-04 16:12:25 EST
> **Observed since:** 2026-12-04 15:55:31 EST
>
> Independent recurrence from bob-cli-uc.4 (Track Card card-floor phase, note #2, 2026-12-04): scripts/test-ledger-tools-task-link-marks-live.cjs 'a viewport-limited build over a 1,000-line note stays fast' repeatedly exceeded its CPU threshold in full npm test (most recently 28.9 ms) while the same file passed 37/37 in isolation on an unchanged tree. Track Card work does not touch task-link marks. Routed by the bob-cli-uc land agent.
>
> **References:** file:explicit:83422d7b77ee554da65b57d2

> **+1** by `1mh--code` · 2026-12-13 17:02:16 EST
> **Observed since:** 2026-12-13 16:42:56 EST
>
> Independent recurrence during the distinct-log-lines implementation on athena: full npm test failed the same  node at 31.9 ms CPU; the unchanged scripts/test-ledger-tools-task-link-marks-live.cjs rerun passed all 37 tests serially.

## References

- file:explicit:98f2378ffdb7a714d3749e61
- file:explicit:83db0e597827cefce81a1721
- file:explicit:83422d7b77ee554da65b57d2

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rh: task-link marks viewport CPU guard still flakes under the full plugin suite [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mh--code][1] | Confirm the task-link viewport perf flake is corroborated after the aggregate test rerun | 3 |
| read-by | [agent:bob-cli-uc.land][2] | Need the candidate report | 1 |
| read-by | [agent:bob-cli-xs.land][3] | Check the CPU-budget flake duplicate before corroborating | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mh.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xs.land.md

<!-- sase:referenced-by:end -->
