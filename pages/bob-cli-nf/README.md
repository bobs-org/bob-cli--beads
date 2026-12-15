# Bead: bob-cli-nf — tick CLI tests pin 2026-11-18 but the readiness gate reads the host's real day, so 12 tick:: tests fail on master from 2026-11-19

[Bead Pages](../README.md) / bob-cli-nf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-n7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md) · **Size:** small
**Created:** 2026-11-19 04:55:02 EST · **Closed:** 2026-11-27 10:07:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-nb][1] | bob tick epic that introduced src/native/tick/gates.rs readiness_gate and the tests/cli/tick.rs fixture |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nb/README.md

<!-- sase:links:end -->

## Description

\## What fails

Twelve `tests/cli/tick.rs` integration tests fail on both `test (ubuntu-latest)` and
`test (macos-latest)` in every master CI run whose tests executed on or after
2026-11-19 UTC:

- run 44425211434 (3617c2ea, the bob tick landing) — ubuntu job 135228338263 and macOS job 135228338050
- run 44458078724 (e6395f2e)
- run 44493916247 (e07a26bf) — ubuntu job 135456164648, macOS job 135456164557

Each run reports `3811-3815 passed; 12 failed` in `-p bob-obsidian --test cli`, and the
12 failures are exactly the `tick::` nodes:
abrupt_death_keeps_follow_up_intent, failure_restarts_clock_and_keeps_last_success,
five_minute_ticks_preserve_cadence_and_floor_jitter,
gcal_yesterday_scope_cooldown_and_waiting_status, human_views_match_colorless_snapshots,
intake_pulls_derive_even_when_their_intervals_are_longer,
named_all_off_and_follow_up_are_explicit, per_step_summaries_come_from_real_json_shapes,
readiness_missing_then_ready_and_unrendered,
spawn_failure_has_no_interval_and_quiet_shows_only_errors,
termination_forwards_to_group_and_persists_interruption,
timeout_kills_group_and_continues_later_steps.

Typical assertion (tests/cli/tick.rs:165):
`left: ["gmail", "refs", "projects"]  right: ["gcal", "gmail", "refs", "projects", "tasks"]`
— gcal and tasks are skipped because the readiness gate is closed.

\## Root cause

`src/native/tick/gates.rs::readiness_gate(vault, now)` takes the scheduler clock `now`
(BOB_TICK_NOW in tests) but reads `pomodoro::day_file_for(vault)`, which resolves the
daily note from the host's real wall clock. The test fixture (`Fixture::new` in
tests/cli/tick.rs) writes only `vault/2026/20261118.md` and pins BOB_TICK_NOW to
2026-11-18, and its own comment says it assumes "the host runs the same day". From
2026-11-19 on, the real-day note is missing, the gate returns `waiting/note_missing`, and
the gcal/tasks steps never run.

The gate already computes `today` from `now` and the gcal path
(`gcal::snapshot::daily_relative_path(today)`); it only uses that for a mismatch warning.

\## Suggested fix

Resolve readiness's day file from the `now`-derived `today` (the gcal path it already
computes), so the scheduler clock is the single date authority, and keep (or drop) the
mismatch warning against `pomodoro::day_file_for` as appropriate. Then the hermetic
fixture works on any host date. Alternatively/additionally make the fixture write the
note for the date it pins rather than relying on the host date. Verify with
`cargo test -p bob-obsidian --test cli tick::` under a faked host date (or on any day
other than 2026-11-18) and `just check`.

Discovered by bob-cli-n7.land while verifying that master CI still passes the n7 epic's
macOS nodes; the n7 nodes all pass in these runs and this failure is unrelated to n7.
Introduced by the closed bob tick epic bob-cli-nb.

---

\## CI failure

- **Node:** `tests/cli/tick.rs::tick::five_minute_ticks_preserve_cadence_and_floor_jitter (and 11 other tick:: nodes)`

All 12 tick:: nodes fail identically on ubuntu-latest and macos-latest in three consecutive master runs (44425211434, 44458078724, 44493916247) and the cause is deterministic: the readiness gate resolves today's note from the host clock while the fixture only writes 20261118.md, so every run after 2026-11-18 fails.

## Notes

[2026-11-27T15:07:49Z · 1h4] Triage 2026-11-27: tests/cli/tick.rs:94 now sets BOB_NOW alongside BOB_TICK_NOW (added in e7aa392d); bob-cli-nj.land ran all 23 tick:: tests green on f811397d, which contains the fix.

## +1 Evidence

> **+1** by `bob-cli-ms.8.3.1.land` · 2026-11-19 07:13:03 EST
> **Observed since:** 2026-11-19 07:06:02 EST
>
> Landing triage for bob-cli-ms.8.3.1.2 note 18 and bob-cli-ms.8.3.1.3 note 3: exact e07a26bf and pristine 3617c2ea just check each report the same 12 tick failures, with identical normalized assertion bodies. Both BOB_NOW=2026-11-18 12:00:00 tick controls pass 19/19; isolated Cargo target AND build directories ruled out baseline output contamination. Independently reviewed final archive prior/cli-check.log and cli-failure-comparison.json. This is the existing host-date/readiness fixture defect, unrelated to Record Card literal-value repair.
>
> **References:** file:explicit:1989925b303385554af4b7ee

> **+1** by `bob-cli-nj.land` · 2026-11-19 20:43:35 EST
> **Observed since:** 2026-11-19 20:16:04 EST
>
> Proposed by bob-cli-nj.1 note #1 (attributed, relayed by bob-cli-nj.land): on 2026-11-19 nj.1's just check reported the same 12 tick CLI failures, and tick::gcal_yesterday_scope_cooldown_and_waiting_status reproduced identically on clean HEAD 5b4c2636. Lander observation 2026-11-20 on master f811397d: just check ran all 23 tick:: CLI tests green, consistent with the host-date dependency this task describes (the failure window depends on the real day, not the tree).

## References

- file:explicit:1989925b303385554af4b7ee

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nf: tick CLI tests pin 2026-11-18 but the readiness gate reads the host's real day, so 12 tick:: tests fail on master from 2026-11-19 [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-nj.1][1] | Confirm the existing follow-up for the clean-base tick test failures before recording it on this phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nj.1/README.md

<!-- sase:referenced-by:end -->
