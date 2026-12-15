# Bead: bob-cli-40 — capture\_pomodoros warning test flakes under parallel cargo test

[Bead Pages](../README.md) / bob-cli-40

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +8
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0vv](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0vv.md) · **Size:** large
**Created:** 2026-10-03 16:14:02 EDT · **Closed:** 2026-10-07 15:25:59 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5c][1] | same parallel-test interference class as the capture_pomodoros flake |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5c/README.md

<!-- sase:links:end -->

## Description

\## Flake report

The test `native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes` in `src/native/capture_pomodoros.rs` intermittently returned a count of 1 where the assertion expected 0 during the full parallel Rust unit suite. The same test passed unchanged when run alone; investigate shared environment or other parallel-test interference and make the test deterministic.

---

\## Flake report

- **Test:** `src/native/capture_pomodoros.rs::missing_note_and_missing_section_are_warning_successes`
- **Repro:** `just all`

Observed 1 failure in 1 full parallel just all run (1,616 passed, 1 failed), then 1 pass in 1 unchanged isolated cargo test run. It did not reproduce serially; the full-suite fail rate is 1/1 observed and serial fail rate 0/1.

## Notes

[2026-10-03T20:22:14Z · 0vv] Further evidence: Two additional unchanged full parallel suite runs also failed this test; total observed parallel result is 3 failures in 3 full runs, while the focused serial rerun passed 1 of 1. The full suite passed with RUST_TEST_THREADS=1 and NO_COLOR unset. The cause of the parallel interference remains unconfirmed.

## +1 Evidence

> **+1** by `bob-cli-46.land` · 2026-10-04 09:45:56 EDT
> **Observed since:** 2026-10-04 09:37:17 EDT
>
> Proposed by bob-cli-46.2 note #3: its full parallel just test failed native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes at line 1196, left 1/right 0, and its unchanged exact isolated rerun passed. Phase already added evidence to bob-cli-2e; land audit confirms the unlocked BOB_DAY_FILE mutation remains and file is untouched by bob-cli-46. Corroborates this existing flake; no additional task created.

> **+1** by `0we--1` · 2026-10-04 11:30:20 EDT
> **Observed since:** 2026-10-04 10:55:09 EDT
>
> Independent reproduction in this continuation: two further unchanged default just all runs both failed native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes at line 1196 with left 1/right 0; the exact filtered cargo test passed 1/1 unchanged. The failure occurs before this test's own BOB_DAY_FILE override, and this module's with_env helper does not acquire a process-wide environment lock. The systemic cause remains unconfirmed.

> **+1** by `0wh` · 2026-10-04 14:15:04 EDT
> **Observed since:** 2026-10-04 13:58:33 EDT
>
> Independent reproduction during install_all restart-on-plugin-change implementation: just all failed native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes at src/native/capture_pomodoros.rs:1196 with left 2 / right 0. Isolated cargo test --lib missing_note_and_missing_section_are_warning_successes then passed 1/1 unchanged, and a subsequent just test passed.

> **+1** by `bob-cli-4i.land` · 2026-10-05 18:06:24 EDT
> **Observed since:** 2026-10-05 17:50:27 EDT
>
> Independently observed by bob-cli-4i.4 (note #1): native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes failed in a full parallel cargo test --lib run on clean base fbc4f43^ (verified with git stash), then passed in the bob-cli-4i land agent's full cargo test run on fbc4f43 (1710 passed, only the unrelated kinds failure). Same BOB_DAY_FILE race that bob-cli-2e describes.

> **+1** by `bob-cli-4q.land` · 2026-10-06 15:52:58 EDT
> **Observed since:** 2026-10-06 15:44:04 EDT
>
> Proposed by bob-cli-4q.4 note #2: unchanged full parallel just all failed the capture_pomodoros missing-note warning test while isolation passed. This lander confirmed the exact serial cargo test passes on ade4b8a; capture_pomodoros.rs is untouched by inbox routing and still tests missing-note before its BOB_DAY_FILE override. Same existing flake; no new task.
>
> **References:** file:explicit:2d458871d70000bc005e69af

> **+1** by `bob-cli-4s.land` · 2026-10-06 19:15:37 EDT
> **Observed since:** 2026-10-06 18:55:54 EDT
>
> Proposed by bob-cli-4s.2 #2 and bob-cli-4s.4 #3: missing_note_and_missing_section_are_warning_successes fails in parallel full-suite runs but passes alone, the same on a clean base. Reproduced again by bob-cli-4s.land: just all on master fe1c05f failed this test in the parallel lib suite (1758 passed, 3 failed). The highlights epic does not touch capture_pomodoros.
>
> **References:** file:explicit:c9877af17f99137230201106

> **+1** by `bob-cli-4w.land` · 2026-10-07 00:28:40 EDT
> **Observed since:** 2026-10-07 00:00:17 EDT
>
> Proposed by bob-cli-4w.3 #5, .5 #3, .6 #2, .9 #1. Independently reproduced by bob-cli-4w.land on master e3e69df: the full parallel just all lib run failed native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes (assertion at src/native/capture_pomodoros.rs:1196); an isolated --exact rerun on the unchanged tree passed 1/1.

> **+1** by `bob-cli-52.land` · 2026-10-07 12:13:45 EDT
> **Observed since:** 2026-10-07 11:51:28 EDT
>
> Proposed by bob-cli-52.2 #3, .4 #1, .5 #4, .6 #1, .7 #1. Independently observed by bob-cli-52.land on master 2d568fa: native::capture_pomodoros::tests::missing_note_and_missing_section_are_warning_successes failed (left 2, right 0, capture_pomodoros.rs:1196) in 2 of 2 full parallel cargo test --lib runs; bob-cli-52 never touched capture_pomodoros.

## References

- file:explicit:2d458871d70000bc005e69af
- file:explicit:c9877af17f99137230201106

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-40: capture_pomodoros warning test flakes under parallel cargo test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0w4.f0--1][1] | Need the flake report to corroborate this just-all failure | 1 |
| read-by | [agent:0we--1][2] | Check whether the parallel-suite corroboration was recorded correctly | 2 |
| read-by | [agent:bob-cli-46.2--3][3] | Need the candidate flake report | 1 |
| read-by | [agent:bob-cli-52.4][4] | Check if known flake tracker matches | 1 |
| read-by | [agent:bob-cli-52.6][5] | citing known parallel flake for phase close | 1 |
| read-by | [agent:bob-cli-5k.2][6] | Need duplicate cause for superseded close | 1 |
| read-by | [agent:research.0e.cdx][7] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][8] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0w4.f0.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0we.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-46.2.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-52.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.2/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md

<!-- sase:referenced-by:end -->
