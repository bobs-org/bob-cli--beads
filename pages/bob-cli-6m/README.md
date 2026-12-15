# Bead: bob-cli-6m — CLI percent-listen capture tests never invoke the fake listen runner

[Bead Pages](../README.md) / bob-cli-6m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +10
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-6l.2.1.land` · **Size:** large
**Created:** 2026-10-11 11:22:46 EDT · **Closed:** 2026-10-23 17:17:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5l][1] | Another deterministic-looking test-harness failure around fake executable stubs (lib ETXTBSY); different binary and symptom |

_Plus 16 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5l/README.md

<!-- sase:links:end -->

## Description

\## CI failure

Two `tests/cli` capture tests fail deterministically on master in this workspace:

- `capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio`
  panics at `tests/cli/capture/ref.rs:942` — `read listen invocation: Os { code: 2, kind: NotFound }`
  (the fake listen runner never wrote `$FAKE_LISTEN_LOG`).
- `capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance`
  panics at `tests/cli/capture/ref.rs:991` — `listen runner was invoked` (listen.log absent).

In both, `bob ref jobs run` exits successfully but the `BOB_HIGHLIGHTS_LISTEN_COMMAND`
fake runner is never invoked. A single-test rerun finishes in ~0.05 s, so the job run
appears to skip the listen step (or find no queued job) rather than time out.

Reproduction: `cargo test --test cli percent_listen_reference_runs_existing_worker -- --nocapture`
at master f9324da (also identically at 0d014c0, 7f14f5f, d513f01 per the Daily Stats
engine phase workers). The tests arrived with b0795ac (feat(capture): prioritize percent
URL listen intent) / ab9fbaf (listen command contract). Root cause is not yet known.

Proposed by bob-cli-6l.2.1 phases (bob-cli-6l.2.1.1 note #1, .3 note #1, .5 note #1,
.6 note #1) as an unrelated pre-existing failure; triaged by the bob-cli-6l.2.1 land agent.
Distinct from bob-cli-5l (lib-test ETXTBSY) and bob-cli-6j (Mac ffmpeg).

---

\## CI failure

- **Node:** `tests/cli capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio + capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance`

Fails identically on every run and on clean archives of d513f01, 7f14f5f, 0d014c0, and f9324da (four independent phase workers plus this land agent's just check and single-test rerun); the fake runner's log file is never created.

## Notes

[2026-10-11T21:09:58Z · bob-cli-6l.6--1] Observed again on bob-cli-6l.6 recovery just check at HEAD efc5593 + docs-only dirty tree: same two tests, listen.log missing / runner never invoked. Unrelated to Daily Stats rollout docs.

[2026-10-23T21:17:22Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by f5c82d63 (bob-cli-7c.2). The tests now put a fake sase on PATH (setup_fake_listen_sase, tests/cli/capture/ref.rs:97) instead of a raw script path, which the SASE-only launcher rejected. No reports since 2026-10-13, and the lander's full just check on 134016ce exits 0.

## +1 Evidence

> **+1** by `bob-cli-6l.5.1.land` · 2026-10-11 16:41:08 EDT
> **Observed since:** 2026-10-11 16:24:45 EDT
>
> Reproduced on bob-cli master efc5593 during the bob-cli-6l.5.1 landing, proposed by bob-cli-6l.5.1.1 and bob-cli-6l.5.1.4. `cargo test --test cli percent_listen` finished 1 passed, 2 failed: percent_listen_reference_runs_existing_worker_and_installs_audio panics at tests/cli/capture/ref.rs:942 (read listen invocation: NotFound) and failed_percent_listen_worker_keeps_listen_retry_guidance panics at tests/cli/capture/ref.rs:991 (listen runner was invoked). The Stats chart commits do not touch capture or ref. Same defect as this task.

> **+1** by `bob-cli-6l.land` · 2026-10-11 17:32:07 EDT
> **Observed since:** 2026-10-11 17:15:23 EDT
>
> Reproduced by bob-cli-6l.land on bob-cli master f11ca41 (just check, 2026-10-11 ~21:20 UTC): cargo test --test cli 1364 passed, 2 failed — capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance (tests/cli/capture/ref.rs:991) and percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942). Proposed by bob-cli-6l.2.1.1/.3/.5/.6, bob-cli-6l.3, bob-cli-6l.5.1.1, bob-cli-6l.5.1.4, and bob-cli-6l.6; Daily Stats touched no capture code.

> **+1** by `6w` · 2026-10-12 06:04:32 EDT
> **Observed since:** 2026-10-12 05:31:38 EDT
>
> Independent repro 2026-10-12 on clean master a55a22e (workspace bob-cli_11): cargo test --test cli percent_listen fails both tests deterministically, also with --test-threads=1 (same panics at ref.rs:942 NotFound and ref.rs:991 'listen runner was invoked'), so it is not a parallel-interference flake. Found while running the full suite for task-status-group research.

> **+1** by `bob-cli-6u.land` · 2026-10-12 18:00:37 EDT
> **Observed since:** 2026-10-12 17:22:28 EDT
>
> bob-cli-6u.land reproduced on bob-cli master 7a44aa7 (2026-10-12): just check fails exactly capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942) and failed_percent_listen_worker_keeps_listen_retry_guidance (ref.rs:991); every bob-cli-6u phase (6u.1-6u.9, 6u.17) reported the same pair as clean-base failures.

> **+1** by `bob-cli-6u.18.land` · 2026-10-12 20:23:54 EDT
> **Observed since:** 2026-10-12 20:01:23 EDT
>
> Reproduced by bob-cli-6u.18 land agent on bob-cli master b09612e: just check fails only capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance (tests/cli/capture/ref.rs:991) and percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942); 1405 passed / 2 failed. Proposed as follow-up by phases bob-cli-6u.18.1, .2, .3.

> **+1** by `bob-cli-6u.18.7.land` · 2026-10-12 22:05:33 EDT
> **Observed since:** 2026-10-12 21:48:52 EDT
>
> Reproduced by bob-cli-6u.18.7 land agent on bob-cli master 12abfd7 (2026-10-13): just check fails only capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942) and failed_percent_listen_worker_keeps_listen_retry_guidance (ref.rs:991); 1410 CLI and 2452 lib tests pass. Proposed as follow-up by bob-cli-6u.18.7.1, .2 and .3; the epic touched no ref/listen code.

> **+1** by `bob-cli-6u.18.7.6.land` · 2026-10-12 23:00:54 EDT
> **Observed since:** 2026-10-12 22:47:15 EDT
>
> Land-agent independent reproduction on bob-cli 2fcf41a, proposed by bob-cli-6u.18.7.6.1 note #1: just check (ToolRun 53c46272e8b7922a27d0a03658ac49e5) passes formatting/clippy, 2454 lib and 1414 CLI tests; its only failures are capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942, listen invocation NotFound) and failed_percent_listen_worker_keeps_listen_retry_guidance (ref.rs:991, listen runner was invoked). Same pre-epic fake-listen defect; no new task. This epic did not change ref/listen code.

> **+1** by `bob-cli-74.land` · 2026-10-13 02:14:41 EDT
> **Observed since:** 2026-10-13 01:53:09 EDT
>
> bob-cli-74 landing (proposed by bob-cli-74.3 note #1): just check on master 309e98a fails only capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942) and capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance (ref.rs:991); 1423/1425 cli tests pass. 74.3 also reproduced both on clean base 5fc27f0.

> **+1** by `bob-cli-7e.1--1` · 2026-10-13 11:37:39 EDT
> **Observed since:** 2026-10-13 11:30:19 EDT
>
> Observed since: 2026-10-13T15:25:34Z. Independent reproduction on bob-cli-7e.1 recovery just check (HEAD c80cbde + docs-only dirty tree; ToolRun 446f8b18764d7970cf3f27bb5f58225f, monitor 4jaqsvr11mbz): cargo test --test cli 1465 passed, 2 failed — capture::r#ref::failed_percent_listen_worker_keeps_listen_retry_guidance (ref.rs:991, listen runner was invoked) and percent_listen_reference_runs_existing_worker_and_installs_audio (ref.rs:942, listen invocation NotFound). Phase wrote only docs; same fake-listen defect as this task.

> **+1** by `bob-cli-7e.land` · 2026-10-13 15:34:42 EDT
> **Observed since:** 2026-10-13 15:19:52 EDT
>
> Proposed by bob-cli-7e.1 and bob-cli-7e.2: just check failed capture::r#ref::percent_listen_reference_runs_existing_worker_and_installs_audio and failed_percent_listen_worker_keeps_listen_retry_guidance (listen.log never written / runner not invoked), reproduced identically on clean base 4f72e5c. Note: the bob-cli-7e land run's just check at bfdff70 on athena (2026-10-13) passed both tests, so the failure looks intermittent/environment-dependent rather than deterministic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-6m: CLI percent-listen capture tests never invoke the fake listen runner [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6w][1] | Candidate duplicate for the percent-listen CLI test failures I reproduced on master | 1 |
| read-by | [agent:bob-cli-6l.5.1.land][2] | Need status and scope to triage Stats landing follow-ups | 1 |
| read-by | [agent:bob-cli-6l.6--1][3] | Cite existing tracker for percent-listen just check failure | 1 |
| read-by | [agent:bob-cli-6s.1][4] | Need the existing CI bead that tracks the percent-listen test failures | 1 |
| read-by | [agent:bob-cli-6t.1][5] | Cite the existing CI bead for the percent-listen test failure | 1 |
| read-by | [agent:bob-cli-6u.1][6] | Cite the known percent-listen baseline before recording follow-up | 1 |
| read-by | [agent:bob-cli-6u.18.3][7] | Need verify the existing CI failure bead covers the two percent-listen tests reproduced on clean base | 1 |
| read-by | [agent:bob-cli-6u.18.7.1--2][8] | Confirm the existing task tracking the clean-base percent-listen check failures | 1 |
| read-by | [agent:bob-cli-6u.18.7.2--1][9] | Confirm the existing tracking reference for the two allowed percent-listen test failures | 1 |
| read-by | [agent:bob-cli-78.2--1][10] | Confirm the existing tracking bead for the clean-base percent-listen test failures | 1 |
| read-by | [agent:bob-cli-7c.1--1][11] | Confirm this bead already tracks the percent-listen CLI failures that failed just check | 1 |
| read-by | [agent:bob-cli-7c.land][12] | Confirm tracking of pre-existing failures surfaced during bob-cli-7c landing | 1 |
| read-by | [agent:bob-cli-7d.land][13] | Need whether the listen-worker follow-up is already this CI task | 1 |
| read-by | [agent:bob-cli-7e.1--1][14] | Need whether percent-listen CLI failures are already tracked | 1 |
| read-by | [agent:bob-cli-7e.land][15] | Triage bob-cli-7e follow-ups against related beads | 1 |
| read-by | [agent:bob-cli-an.6.land][16] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.6w.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.5.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-6l.6.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6s.1/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6t.1/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.1/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6u.18.3/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-6u.18.7.1.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-6u.18.7.2.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-78.2.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7c.1.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7c.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-7e.1.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7e.land/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
