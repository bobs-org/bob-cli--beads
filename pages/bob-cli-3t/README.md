# Bead: bob-cli-3t — ob lock\_wait\_behavior intermittently fails with Contended under parallel cargo test

[Bead Pages](../README.md) / bob-cli-3t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-3s.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-3s.land.md) · **Size:** large
**Created:** 2026-10-03 07:37:00 EDT · **Closed:** 2026-10-23 17:16:36 EDT

## Description

Intermittent full-suite failure of native::ob::tests::lock_wait_behavior, proposed as a follow-up by bob-cli-3s.4. See the flake report below for the evidence and the suspected flock fork-inherited-fd mechanism.

---

\## Flake report

- **Test:** `src/native/ob.rs::tests::lock_wait_behavior`
- **Repro:** `cargo test (full suite, default parallelism)`

Reported by phase bead bob-cli-3s.4 (epic bob-cli-3s, a structural split of capture_clip that does not touch src/native/ob.rs) on 2026-10-03: during full-suite default-parallel `just all` / `cargo test` runs, `native::ob::tests::lock_wait_behavior` failed intermittently with a `Contended` lock error. It passed in isolation and sometimes under `--test-threads=4`. The fail rate was not measured; it appeared in at least one of several full-suite runs. The bob-cli-3s land run's own `just all` passed.

Suspected root cause (unconfirmed; the exact failing `expect` was not captured): `try_acquire_lock` uses an flock-style `try_lock_exclusive`, which belongs to the open file description. After the test's `drop(held)`, another lib test thread that is spawning a child process (many lib tests run `git` via `Command`) can still hold a fork-inherited duplicate of the lock fd until its `exec` closes it (CLOEXEC). During that window, the immediate `try_acquire_lock().expect("re-acquire lock")` sees `WouldBlock` and panics with `Contended`. The only `expect`s in this test that can surface `Contended` are "initial lock" and "re-acquire lock"; the waiter and zero-budget paths return `LockWaitError::Timeout` instead.

Check this before fixing. One option is to make the re-acquire tolerate a brief inherited-fd window (for example, `acquire_lock_waiting` with a short budget) without weakening the callback-count assertions. Do not serialize the whole suite.

## Notes

[2026-10-23T21:16:36Z · bob-cli-an.6.land] Obsolescence sweep (bob-cli-an.6 lander): fixed by 57a29004 ("harden lock_wait_behavior against fork-inherited fd flake"). Both acquires retry for up to 10 s (src/native/ob.rs:460-473, :536-551). lock_wait_behavior passes in the lander's parallel just check on 134016ce, and it has not recurred since 2026-10-09.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-3t: ob lock_wait_behavior intermittently fails with Contended under parallel cargo test [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-5y.land--3][1] | verify fix before final declaration | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:bob-cli-ii.4.1.land][3] | Need the candidate report: same flock fork-inherited-fd flake mechanism | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5y.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ii.4.1.land.md

<!-- sase:referenced-by:end -->
