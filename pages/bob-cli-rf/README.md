# Bead: bob-cli-rf — install\_ui live PTY test misses the 80 ms 'compiling dependencies 87/235' frame under the 100 ms frame throttle

[Bead Pages](../README.md) / bob-cli-rf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-qj.5.1.land` · **Size:** small
**Created:** 2026-11-27 15:41:52 EST

## Description

\## Flake report

- **Test:** `scripts/lib/install_ui/tests/test_live.py::test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter`
- **Repro:** `python3 -B -m unittest discover -s scripts/lib/install_ui/tests -t scripts/lib -k test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter`

Proposed by bob-cli-qj.5.1.6 (note #2, PROPOSED FOLLOW-UP), triaged by the bob-cli-qj.5.1 land agent.

- bob-cli-qj.5.1.6 saw it fail during `just check-scripts` on a clean base tree (2026-11-27, apollo): `StopIteration` at `next(i for i, frame in enumerate(frames) if "compiling dependencies 87/235" in frame)` (scripts/lib/install_ui/tests/test_live.py:406).
- The bob-cli-qj.5.1 land agent reran it serially 5/5 green on an unchanged tree (bob-cli master 6f12dd0d, apollo, 2026-11-27): `python3 -B -m unittest discover -s scripts/lib/install_ui/tests -t scripts/lib -k test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter`.
- Fail rate: 1 observed failure vs 5 serial passes; the failure came under parallel host load.

Likely root cause (confident): `scripts/lib/install_ui/live.py:402` draws a frame only when `now - last_frame >= 0.1` (100 ms throttle), but the test's fake cargo transcript holds the `Building [==>] 87/235: serde` state for only `delay=0.08` s before `Compiling bob-obsidian` replaces it. The deps frame is therefore only captured when a throttled frame happens to land inside an 80 ms window, which load easily misses. Fix: hold the deps line longer than the frame throttle (e.g. 0.3 s) in the fixture, or have the test assert on the final state sequence instead of a sampled frame.

## +1 Evidence

> **+1** by `bob-cli-t6.8.1.land` · 2026-12-03 06:14:42 EST
> **Observed since:** 2026-12-03 06:08:14 EST
>
> Triaged bob-cli-t6.8.1.1 note #3: its clean-base install_ui StopIteration at compiling dependencies 87/235 matches this existing flake. On landing tree 9a592c469 the single test passed (1 test, 1.924s) without edits, consistent with the timing-window diagnosis; scripts/lib/install_ui was untouched by the re-root. No duplicate task.

> **+1** by `bob-cli-ts.land` · 2026-12-03 18:52:44 EST
> **Observed since:** 2026-12-03 18:35:07 EST
>
> Independently reported by bob-cli-ts.5 (note #3, 2026-12-03 15:30 EST): just check-scripts fails only the scripts/lib/install_ui live test expecting the 'compiling dependencies 87/235' frame, identically on a clean base, unrelated to album editions; relayed by the bob-cli-ts land agent.

> **+1** by `bob-cli-us.land` · 2026-12-06 13:35:32 EST
> **Observed since:** 2026-12-06 13:30:11 EST
>
> Independently reported by bob-cli-us.2 (note #2, 2026-12-06 07:17 EST): just check-scripts failed 151/152 with StopIteration on the 'compiling dependencies 87/235' frame in RunnerPtyTests.test_real_cargo_install_transcript_uses_correct_phases_and_hides_chatter, identically on clean base 53da7f25 in an isolated worktree. The bob-cli-us land agent reran the install_ui suite on master b0cf3efb (athena, 2026-12-06) and it passed 152/152 with scripts/lib/install_ui untouched, which fits the 80 ms vs 100 ms frame-throttle timing diagnosis. Relayed by bob-cli-us.land.

> **+1** by `bob-cli-xr.land` · 2026-12-14 01:21:21 EST
> **Observed since:** 2026-12-14 00:25:39 EST
>
> Independently reported by bob-cli-xr.1 (note #1, 2026-12-13): just check-scripts failed only this live PTY test with StopIteration on the 'compiling dependencies 87/235' frame, identically on a clean base tree, while it changed only scripts/dev/bob-host-currency. scripts/lib/install_ui is untouched by epic bob-cli-xr. Relayed by the bob-cli-xr land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rf: install_ui live PTY test misses the 80 ms 'compiling dependencies 87/235' frame under the 100 ms frame throttle [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-qj.5.1.land][1] | Confirm the new flake task is ready | 1 |
| read-by | [agent:bob-cli-us.land][2] | Need the candidate report for the install_ui live PTY failure proposed by bob-cli-us.2 | 1 |
| read-by | [agent:bob-cli-xr.land][3] | Candidate duplicate for a bob-cli-xr proposed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qj.5.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-us.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xr.land/README.md

<!-- sase:referenced-by:end -->
