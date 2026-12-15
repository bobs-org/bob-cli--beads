# Bead: bob-cli-5c — note\_ready scan\_excludes\_r3\_and\_r7\_paths flakes under parallel cargo test

[Bead Pages](../README.md) / bob-cli-5c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-52.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-52.land.md) · **Size:** large
**Created:** 2026-10-07 12:14:20 EDT · **Closed:** 2026-10-07 15:26:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-2e][1] | same env-mutation race class |
| related | [bead:bob-cli-40][2] | same parallel-test interference class as the capture_pomodoros flake |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-2e/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-40/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `src/native/note_ready/tests.rs::scan_excludes_r3_and_r7_paths`
- **Repro:** `cargo test --lib (full parallel suite)`

Observed during the bob-cli-52 landing on unchanged master 2d568fa (athena):
- First full parallel `just all` lib run: `native::note_ready::tests::scan_excludes_r3_and_r7_paths ... ok`.
- Second full parallel run (`cargo test --no-fail-fast --tests`) on the same tree: FAILED, panicking at src/native/note_ready/tests.rs:420 (`assert_eq!(entry.count, 1, "only the plain task counts")`).
- So far 1 failure in 2 parallel runs on the same tree. bob-cli-52.5 note #4 independently saw the note_ready r3/r7 test flake under parallel load on its clean base tree; it passed when run alone.

Not caused by bob-cli-52: that epic never touched src/native/note_ready/. A likely class is process-wide environment mutation by other parallel unit tests. Several unit tests call `env::set_var`: highlights_ref/fetch.rs (18), highlights_ref/tests/audio.rs, listen.rs, ref_jobs/kick.rs, capture_pomodoros.rs, capture_complete tests, completion, ob.rs, and highlights_ref/ingest.rs. That would be the same class as bob-cli-40 (capture_pomodoros) and bob-cli-2e, but nobody has confirmed the root cause. Investigate which env var or shared state `scan_fixture` reads, then make the test deterministic.

## Notes

[2026-10-07T16:14:54Z · bob-cli-52.land] RELATED: bob-cli-40 (capture_pomodoros parallel flake, same interference class) and bob-cli-2e (serialize env-mutating tests). Typed artifact related links were rejected by artifact-link event-store corruption (operation_id reused); relation retained here.

[2026-10-07T19:26:09Z · bob-cli-5k.2] done: confirmed BOB_NOW interference as the cause — scan_excludes_r3_and_r7_paths reads BOB_NOW twice via current_datetime (tomorrow_string, then the scan) while capture_complete tests held BOB_NOW=2026-09-30 concurrently; a flip between the reads changes the Future-task count (matches the 3n.12.9 evidence). The shared thread-local isolation removes all cross-test BOB_NOW mutation (no test set_var remains outside the facility), so both reads always agree; test green in 20/20 subset runs and every full lib run (1874/1874) on athena, tree master 6244ddd plus uncommitted phase diff

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5c: note_ready scan_excludes_r3_and_r7_paths flakes under parallel cargo test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5k.2][1] | Need BOB_NOW variant cause to confirm | 1 |
| read-by | [agent:research.0e.cdx][2] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][3] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][4] | research audit for impact ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-5k.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md

<!-- sase:referenced-by:end -->
