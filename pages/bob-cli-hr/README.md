# Bead: bob-cli-hr — ref\_library extra\_pass\_and\_additive\_id\_resolution wall-clock ratio check flakes under full lib suite load

[Bead Pages](../README.md) / bob-cli-hr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ho.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ho.land.md) · **Size:** small
**Created:** 2026-11-05 21:45:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gz][1] | Sibling load-sensitive wall-clock perf-gate flake in the lib suite; same fix pattern |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gz/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `src/native/ref_library/tests.rs::extra_pass_and_additive_id_resolution_agree_on_the_fixture`
- **Repro:** `cargo test -p bob-obsidian --lib`

Proposed by bob-cli-ho.2 note #3 (epic bob-cli-ho, phase period_ids); triaged by bob-cli-ho.land.

- Observed: one failure under the full `cargo test -p bob-obsidian --lib` suite load on athena
  (2026-11-05, while bob-cli-ho.2 ran the full lib suite); the phase reran it in isolation and it
  passed on the same tree. The failure message was not recorded.
- Land agent reran it three times serially on master 44c5c8c8: 3/3 pass (0.05 s each).
- Fail rate: 1 of 1 observed full-suite runs by ho.2; 0 of 4 isolated runs.

Likely root cause (read, not proven): `src/native/ref_library/tests.rs:957` asserts
`extra_time <= additive_time * 20`, two wall-clock durations returned by
`blocked_by::measure_id_resolution`. Under parallel suite load either measurement can be
preempted, so a sub-millisecond `additive_time` lets one scheduler stall in `extra_time` break the
20x ratio. The count assertion (`extra_n <= additive_n`) is deterministic and is not the suspect.
Fix direction: keep the deterministic count check; make the timing check robust (best-of-N
samples, CPU time, or a floor on `additive_time`) or move it behind an explicit perf gate, rather
than widening the ratio. Compare closed sibling flakes bob-cli-ca, bob-cli-gz (load-sensitive
perf gates).

## +1 Evidence

> **+1** by `bob-cli-ir.land` · 2026-11-09 14:08:55 EST
> **Observed since:** 2026-11-09 13:38:17 EST
>
> Independent observation relayed by bob-cli-ir.land from bob-cli-ir.6 note #2 (agent bob-cli-ir.6--2, 2026-11-09 02:32 EST): failed once during just check under full-suite load with the recorded message extra 125.6ms vs additive 5.5ms (budget extra <= additive * 20), then passed in isolation (0.04s) and on a full rerun. Same wall-clock ratio assertion (now src/native/ref_library/tests.rs:969). Unrelated to Record Notes capture-complete work.

> **+1** by `bob-cli-q5.9.1.land` · 2026-11-28 09:48:34 EST
> **Observed since:** 2026-11-28 09:29:43 EST
>
> Independent observation relayed by bob-cli-q5.9.1.land from bob-cli-q5.9.1.2 note #1 (2026-11-27 21:44 EST, bob-cli master with the q5.9.1.2 snooze fix, later commit 684811a9): src/native/ref_library/tests.rs::extra_pass_and_additive_id_resolution_agree_on_the_fixture failed once under the full parallel workspace suite with extra 685ms vs additive 28ms (ratio budget extra <= additive * 20), then passed alone in 0.06s and in the phase's earlier full run. The phase changed only snooze cli/when code and docs, so it did not cause this. Same wall-clock ratio root cause as described here.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hr: ref_library extra_pass_and_additive_id_resolution wall-clock ratio check flakes under full lib suite load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-q5.9.1.land][1] | Need the candidate report for q5.9.1 follow-up triage | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-q5.9.1.land/README.md

<!-- sase:referenced-by:end -->
