# Bead: bob-cli-gz — capture\_pomodoros\_agenda::september\_shaped\_vault\_finishes\_fast flakes under full-suite load

[Bead Pages](../README.md) / bob-cli-gz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-go.4.1.land` · **Size:** small
**Created:** 2026-11-03 22:28:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-hr][1] | Sibling load-sensitive wall-clock perf-gate flake in the lib suite; same fix pattern |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-hr/README.md

<!-- sase:links:end -->

## Description

The test times agenda scanning and filesystem note reads with SystemTime and asserts elapsed.as_millis() < 250. bob-cli-go.4.1.2 notes #1-2 report one 263ms failure in a full-suite run (4877 other tests passed), followed by a passing isolated rerun on the same tree. Serial full-suite failure rate is unknown. This lander inspected the unchanged timer in src/native/capture_pomodoros_agenda.rs:2366-2423; this report carries the proposing phase evidence, not a new observed failure. Make the test insensitive to shared-host scheduling/filesystem noise while preserving meaningful bounded-work coverage; use the neighboring read-count test as precedent, and separate any deliberate latency benchmark. Do not weaken a product latency requirement merely to make the gate green.

---

\## Flake report

- **Test:** `native::capture_pomodoros_agenda::tests::september_shaped_vault_finishes_fast`
- **Repro:** `cargo test --workspace --no-fail-fast`

Proposing bead bob-cli-go.4.1.2 notes #1-2: one full-suite failure at 263ms against <250ms; isolated rerun passed on unchanged tree. Observed fail/pass pair 1/2, total independent rate unknown, serial full-suite result unknown. Lander verified the timer remains unchanged at e253ce17; no independent repeat claimed.

## Notes

[2026-11-04T03:41:00Z · bob-cli-go.4.1.land] Independent landing verification: the unchanged test passed in the full workspace suite on e253ce17, ToolRun c518d637f694f3611f2960783de89349. Library result 4895 passed, 0 failed, 2 ignored. This does not retract the proposing phase fail/pass evidence; confirms the load-dependent test can pass under the full suite too.

## +1 Evidence

> **+1** by `bob-cli-nh.land` · 2026-11-20 10:58:42 EST
> **Observed since:** 2026-11-20 10:40:01 EST
>
> Relayed from bob-cli-nh.8 note #11 (triaged by bob-cli-nh land agent; not re-run here): during nh.8's just check on 2026-11-20, capture_pomodoros_agenda::september_shaped_vault_finishes_fast failed once under full-suite load at 449ms and passed 3/3 when run alone on the same tree.

> **+1** by `bob-cli-q7.land` · 2026-11-26 04:00:36 EST
> **Observed since:** 2026-11-26 03:40:34 EST
>
> bob-cli-q7.land relaying bob-cli-q7.2 note #1 (PROPOSED FOLLOW-UP): q7.2 observed a wall-clock failure of september_shaped_vault_finishes_fast under parallel full-suite load on clean master 2026-11-25; it passed in the q7 lander's full just check at 8ee8d03c, consistent with a load-dependent flake rather than a deterministic regression.

> **+1** by `bob-cli-q5.3.1.land` · 2026-11-26 05:45:45 EST
> **Observed since:** 2026-11-26 05:40:21 EST
>
> Landing triage relays bob-cli-q5.3.1.1 note #3: september_shaped_vault_finishes_fast failed under capture/full-suite load but passed in isolation with the phase applied. This is the existing agenda wall-clock flake; this lander has not rerun the timing test. No new task.

> **+1** by `bob-cli-s8.land` · 2026-12-01 03:48:04 EST
> **Observed since:** 2026-12-01 03:42:55 EST
>
> Relayed from bob-cli-s8.7 note #4 (triaged by bob-cli-s8 land agent; not re-run here): during s8.7's cargo test lib run on 2026-11-30 (8490 passed), native::capture_pomodoros_agenda::tests::september_shaped_vault_finishes_fast failed once at 407ms under 16-thread load on apollo and passed in isolation (0.10s) on the same tree. s8.7 was a docs-and-plugin phase that did not touch the timer. Evidence log was /tmp/cli-test.log on apollo (not preserved).

> **+1** by `bob-cli-sd.land` · 2026-12-02 06:37:25 EST
> **Observed since:** 2026-12-02 06:33:06 EST
>
> bob-cli-sd.land triage of bob-cli-sd.3 note #1 (PROPOSED FOLLOW-UP, 2026-11-30): capture_pomodoros_agenda::september_shaped_vault_finishes_fast failed once under full-lib parallel load on the sd.3 MOVED-grammar tree (8448 passed, 1 failed), then passed in isolation 3/3 at 0.04-0.06s. Same 250ms wall-clock assertion; independent full-suite recurrence on a different tree than the prior reporters.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-gz: capture_pomodoros_agenda::september_shaped_vault_finishes_fast flakes under full-suite load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-go.4.1.land][1] | Confirm follow-up evidence and ready state before staging landing repair | 1 |
| read-by | [agent:bob-cli-nh.land][2] | Check status for follow-up triage routing | 1 |
| read-by | [agent:bob-cli-s8.land][3] | Need the candidate report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-go.4.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md

<!-- sase:referenced-by:end -->
