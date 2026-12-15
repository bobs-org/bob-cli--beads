# Bead: bob-cli-5o — capture\_with\_kick\_returns\_before\_the\_clip\_finishes flakes under full-suite load

[Bead Pages](../README.md) / bob-cli-5o

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5k.land.md) · **Size:** large
**Created:** 2026-10-07 21:34:21 EDT · **Closed:** 2026-10-26 12:44:04 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-3j][1] | same full-suite load flake runs also failed 3j's completion timing tests (3j note #8) |
| related | [bead:bob-cli-5k.5][2] | proposed by bob-cli-5k.5--2 notes #2/#3 |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-3j/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5k/bob-cli-5k.5.md

<!-- sase:links:end -->

## Description

capture::r#ref::capture_with_kick_returns_before_the_clip_finishes failed once under full-suite parallel load and passed in isolation on an unchanged tree. Its 10 s wall-clock budget, and the detached ref-jobs kick it exercises, are load-sensitive.

---

\## Flake report

- **Test:** `tests/cli/capture/ref.rs::capture_with_kick_returns_before_the_clip_finishes`
- **Repro:** `just check (full-suite parallel load on athena)`

Proposed by phase bead bob-cli-5k.5--2 (notes #2 and #3, PROPOSED FOLLOW-UP) during epic bob-cli-5k; triaged by bob-cli-5k.land.

- On athena, 2026-10-07, a 21:02 `just check` run failed this test together with two completion bash readline tests. Those completion flakes are recorded on active epic bob-cli-3j, note #8.
- The 20:39 full run was green.
- The test passed when retried isolated, both on the phase tree and on a stashed clean base, so the tasks-sandbox change did not cause it.
- The failure message was not recorded.
- bob-cli-5k.land ran 2 `just check` passes on master 74c2afc (load ~76-82) with 1180/1180 CLI passing, so there was no recurrence.

What the test does (tests/cli/capture/ref.rs ~line 893, added by c9b361b / bob-cli-52.7):
- It runs `bob capture -f json <ARTICLE_URL>` with the ref-jobs kick enabled and a 20 s `sleep` web-clip adapter.
- It asserts the capture returns in under 10 s and queues one file.
- Under heavy load the capture plus detached-kick spawn may exceed the 10 s wall-clock budget, or the kick may briefly hold the call's pipes.
- The cause is unconfirmed. Next step: capture the failing assertion message (elapsed time vs. placement or queued count) under `cargo test --test cli -- --test-threads=64` with a concurrent build.

## Notes

[2026-10-26T16:44:04Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land] Fixed by batch-13 phase capture-kick-flake (bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.3), bob-cli 6a470ebe. Demonstrated cause: spool::move_job (src/native/ref_jobs/spool.rs:777) installs the claimed job in running/ before removing its pending/ copy. A kicked worker claiming the job while the test counted queued_files() therefore saw 2 physical paths for 1 job. The test now asserts the distinct pending+running job ids equal exactly the id the capture JSON reports. The real kick, the 20 s fake clip, the queued-placement assertion, and the under-10 s return guard are unchanged; the budget was not widened. New fixture queued_job_ids_deduplicate_a_claim_overlap_and_keep_extra_jobs reproduces the overlap (old count 2, ids 1) and keeps distinct extra jobs. Phase: 64-thread CLI suite 2,208/2,208 and just check exit 0 (monitors y96gap9fg4xx, np31h05s992f). Limitation: the historical panic text was never recovered, so this is the demonstrated race, not a replay. Lander just check on 5e8c6ecd (plus the compile fix): both tests pass.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5o: capture_with_kick_returns_before_the_clip_finishes flakes under full-suite load [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land][1] | Need target task status and notes before closing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][2] | Check whether 5o is the ETXTBSY race fixed by batch 8 or a distinct flake for batch-9 ranking | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
