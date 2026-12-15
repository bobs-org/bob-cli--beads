# Bead: bob-cli-5l — Lib test executable stubs exec with ETXTBSY under parallel cargo test --lib

[Bead Pages](../README.md) / bob-cli-5l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +12 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-5k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-5k.land.md) · **Size:** small
**Created:** 2026-10-07 21:32:30 EDT · **Closed:** 2026-11-27 16:54:28 EST

## Previously Closed

> ↺ Closed 2026-10-25T12:33:56Z · done
>
> (none)
>
> Reopened 2026-11-23T01:47:06Z by a +1 from @bob-cli-pf.2.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-5k.2][1] | proposed by bob-cli-5k.2 note #1 during env-isolation stress runs |
| related | [bead:bob-cli-6m][2] | Another deterministic-looking test-harness failure around fake executable stubs (lib ETXTBSY); different binary and symptom |
| related | [bead:bob-cli-8q][3] | Another parallel-load test flake under just check; different test (PTY completion driver, not exec ETXTBSY), possibly shared load sensitivity |
| related | [bead:bob-cli-o][4] | bob-cli-o fixed the same fork/writable-fd ETXTBSY race for tests/cli helpers only; reuse its scratch+cp writer |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-5k/bob-cli-5k.2.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-6m/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-8q/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-o/README.md

<!-- sase:links:end -->

## Description

Lib-test executable stubs (fake curl, fake listen scripts, ref-job kick scripts) are written in place with fs::write, so a concurrently forked test thread can make their exec fail with ETXTBSY under parallel `cargo test --lib`. bob-cli-o fixed the identical race only for the tests/cli helpers.

---

\## Flake report

- **Test:** `src/native/highlights_ref/fetch.rs::tests::write_fake_curl`
- **Repro:** `for i in $(seq 26); do cargo test --lib -- --test-threads=64; done`

Proposed by phase bead bob-cli-5k.2 (note #1, PROPOSED FOLLOW-UP) during epic bob-cli-5k; triaged by bob-cli-5k.land.

- On athena, 2026-10-07, 2 of 26 default-parallel full `cargo test --lib` runs failed a `native::highlights_ref::fetch::tests` case with `Text file busy (os error 26)` when exec-ing a just-written, unique-path `fake-curl.sh`.
- 0 of 20 base runs failed, and 0 of 20 isolated fetch-loop runs failed.
- bob-cli-5k.land then ran 2 `just check` passes and 5 `cargo test --lib` runs on master 74c2afc (load ~76-82) without a recurrence.
- The failure needs other test threads forking at the same moment, so it shows up only under full-suite parallel load.

Root cause: this is the same ETXTBSY race that bob-cli-o fixed for the CLI-side helpers only.
- Lib test helpers write the stub in place with `fs::write` and then `set_permissions`. Examples: `write_fake_curl` in `src/native/highlights_ref/fetch.rs` (~line 364), `write_executable` in `src/native/highlights_ref/listen.rs` (~line 699), and `write_executable` in `src/native/ref_jobs/kick.rs` (~line 185).
- While the writable fd is open, another test thread can `fork`. The child inherits the fd until its own `exec` closes it (O_CLOEXEC).
- If this thread `exec`s the stub inside that window, the kernel refuses with ETXTBSY.

Fix: lib tests have no shared stub writer, so give them one that applies bob-cli-o's pattern.
- The pattern lives in `tests/cli/support.rs` `write_executable` (~line 473): write a scratch payload, then `cp` it onto a fresh inode, so the test process never holds a writable fd on the executed path.
- Route every lib-test executable stub writer through it. Also audit `src/native/gkeep/{pull,adapter}.rs` tests.
- Optionally port bob-cli-o's `executable_stubs_stay_executable_while_other_threads_fork` regression test.

## Notes

[2026-10-25T12:33:56Z · bob-cli-an.6.6.6.5.6.5.5.land] Verified by batch-8 lander (bob-cli-an.6.6.6.5.6.5.5.land). bob-cli f4f6a9ca (phase .5) adds #[cfg(test)] crate::native::test_stub::write_executable_stub, the bob-cli-o pattern: a unique scratch payload, a cp child onto a fresh inode, then a path-based chmod 0755. It also ports the fork-stress regression executable_stubs_stay_executable_while_other_threads_fork. All 8 lib-test stub writers now route through it: fetch write_fake_curl, listen, kick, note_snapshot/profile, gkeep adapter, task_move commit-msg hook, diagrams, create. Lander grep of src/ finds no other test writer with exec mode; the remaining set_permissions/0o755 hits are production or 0o000/0o644 lock tests. The +11 corroborations name only fetch, listen, and kick, all covered. Lander reran cargo test --lib -- --test-threads=64 three times: 3412 passed, 0 failed each, no ETXTBSY. just check exit 0 (5644 passed, 0 failed).

[2026-11-23T01:47:38Z · bob-cli-pf.2.1.land] Correction to this lander’s +1 source detail: FakeGog::new at tests/gmail_support/mod.rs:234 uses fs::copy(FAKE_GOG_SRC, &path) followed by chmod_exec, not fs::write. It is still a parent-process file copy holding a writable destination descriptor; the existing safe helper uses a separate cp process. The Spotify writer does use fs::write. The phase fail/pass observations are unchanged.

[2026-11-27T21:54:28Z · bob-cli-re.2] Executable-stub race repaired: lib spotify write_short_link_curl, gmail worker fake-bob, gmail sync + host_catalog + bank git hooks now route through native::test_stub::write_executable_stub; gmail/gcal FakeGog+FakeBrowser copies, gkeep adapters, token/editor scripts, git hooks, fake shells and fake-curl writers across 15 integration binaries now use child-cp writers (new tests/exec_stub shared module; tests/cli uses support::write_executable). Verified: fork-stress test passes repeatedly, spotify 9/9, gmail_transport 5/5, all gmail/gcal/gkeep/randomize/dataview/tasks binaries green, cli 4282 pass, full just check shows zero ETXTBSY; only failures are 6 type-lead tests that fail identically on the base tree (owned by bob-cli-rb). No in-process writable descriptor remains on executed stubs; resolution-only gog fakes and the permission-assertion desktop_notify fake intentionally untouched.

## +1 Evidence

> **+1** by `bob-cli-5k.land` · 2026-10-07 22:01:01 EDT
> **Observed since:** 2026-10-07 21:43:40 EDT
>
> Independent repro during bob-cli-5k landing (2026-10-07, athena): native::ref_jobs::kick::tests::kicked_child_leaves_session_and_stdio failed under just check load with Text file busy (os error 26) exec-ing the just-written fake-bob.sh probe script, and passed in isolation (0.16s). Same in-place stub-write race; kick.rs is in this bead's listed scope.

> **+1** by `bob-cli-6u.land` · 2026-10-12 18:00:42 EDT
> **Observed since:** 2026-10-12 17:22:28 EDT
>
> Proposed by bob-cli-6u.3 note #2 (2026-10-12): highlights_ref listen lib test run_listen_reports_interrupt_exits failed once under full-suite parallel cargo test with ETXTBSY exec-ing the listen render stub, then passed in isolation on both base and the phase tree — same in-place stub-writer race (src/native/highlights_ref/listen.rs write_executable). Triaged by bob-cli-6u.land.

> **+1** by `bob-cli-7n.land` · 2026-10-14 15:19:52 EDT
> **Observed since:** 2026-10-14 14:57:44 EDT
>
> Independent reproduction during the bob-cli-7n landing (athena, 2026-10-14, master 908b3ef). A full just check failed only native::highlights_ref::fetch::tests::curl_passes_q_as_first_argument, with 'run curl …/fake-curl.sh: Text file busy (os error 26)' (2570 passed, 1 failed). Three isolated reruns with cargo test --lib curl_passes_q_as_first_argument all passed. This is the same in-place write_fake_curl stub race; the epic did not touch highlights_ref.

> **+1** by `bob-cli-87.7--1` · 2026-10-16 16:29:18 EDT
> **Observed since:** 2026-10-16 16:17:16 EDT
>
> Independent repro during bob-cli-87.7 just check (athena, 2026-10-16): native::highlights_ref::fetch::tests::curl_passes_q_as_first_argument failed with 'run curl …/fake-curl.sh: Text file busy (os error 26)' (2849 passed, 1 failed under cargo test --lib --no-fail-fast). Isolated cargo test --lib curl_passes_q_as_first_argument passed. Same in-place write_fake_curl stub race; this phase did not touch fetch.rs.

> **+1** by `bob-cli-87.13.land` · 2026-10-17 19:44:41 EDT
> **Observed since:** 2026-10-17 19:36:38 EDT
>
> Triaged bob-cli-87.13.2 PROPOSED FOLLOW-UP note #2: monitor mxeyezj9ypb0 failed native::highlights_ref::fetch::tests::curl_pins_the_checked_address_with_resolve with Text file busy (os error 26), and monitor 1p75wv4yv9cr later passed on the unchanged phase tree. Same in-place write_fake_curl executable-stub race already scoped here; no snapshot changes touch fetch. Evidence relayed from the proposing bead and monitor, not a fresh reproduction by this lander.

> **+1** by `bob-cli-9c.land` · 2026-10-18 17:25:51 EDT
> **Observed since:** 2026-10-18 17:09:59 EDT
>
> Reported by phase bob-cli-9c.4 (PROPOSED FOLLOW-UP note #1, 2026-10-18): native::highlights_ref::fetch::tests::curl_pins_the_checked_address_with_resolve failed once under full just check with 'Text file busy (os error 26)' exec-ing its fake-curl.sh; it passed when rerun alone and on the clean base tree. Same lib-side fake-curl fs::write/exec race; triaged by bob-cli-9c.land.

> **+1** by `bob-cli-9y.1.1.land` · 2026-10-19 19:24:32 EDT
> **Observed since:** 2026-10-19 18:34:12 EDT
>
> Independent reproduction during bob-cli-9y.1.1 landing repairs (athena, 2026-10-19, HEAD 8b0f3782 plus uncommitted landing-repair tree). First `just check` failed only `native::highlights_ref::fetch::tests::curl_pins_the_checked_address_with_resolve` with `run curl …/fake-curl.sh: Text file busy (os error 26)` while exec-ing the just-written stub; all other targets including 1860 CLI tests passed. Isolated `cargo test --lib curl_pins_the_checked_address_with_resolve` then passed, and a second `just check` on the same tree passed. Same in-place `write_fake_curl` stub race already scoped here; this tale did not touch `fetch.rs`. `bob-cli-8q` is a different PTY flake.

> **+1** by `bob-cli-a2.land` · 2026-10-20 13:54:20 EDT
> **Observed since:** 2026-10-20 13:19:46 EDT
>
> Relayed by bob-cli-a2.land from bob-cli-a2.15 note #5 (just check on 8755ffc8: native::highlights_ref::fetch::tests::fetch_covers_redirects_statuses_and_exit_codes hit 'Text file busy (os error 26)' executing fake-curl.sh under the full parallel lib run; isolated rerun passed) and bob-cli-a2.2 note #1 (curl_pins_the_checked_address_with_resolve and curl_passes_q_as_first_argument, same ETXTBSY, isolated reruns passed). The land agent's own just check on eefdeb47 passed.

> **+1** by `bob-cli-an.6.6.land` · 2026-10-24 05:24:35 EDT
> **Observed since:** 2026-10-24 03:56:42 EDT
>
> Independent repro on athena, 2026-10-24, lander bob-cli-an.6.6: full 'just check' on master 05443159 plus an unrelated highlights_ref mod.rs change failed only native::highlights_ref::fetch::tests::curl_pins_the_checked_address_with_resolve with 'run curl .../fake-curl.sh: Text file busy (os error 26)'. An immediate rerun of cargo test --lib on the unchanged tree passed all lib tests. This is the same ETXTBSY executable-stub race, on a stub this bead does not yet list.

> **+1** by `bob-cli-an.6.6.6.5.6.5.land` · 2026-10-24 13:27:16 EDT
> **Observed since:** 2026-10-24 13:14:41 EDT
>
> Relayed independent evidence from proposing phase bob-cli-an.6.6.6.5.6.5.1 note #4: its full just check failed native::highlights_ref::fetch::tests::curl_pins_the_checked_address_with_resolve with Text file busy, the failure also reproduced on the clean base, and the node passed in isolation. Same in-place fake-curl executable-stub race already scoped here and already observed on this exact node by earlier landers; no new task. The batch-7 lander inspected source/notes and is relaying the phase reproduction, not claiming a fresh local failure.

> **+1** by `bob-cli-bc.land--1` · 2026-10-24 16:40:20 EDT
> **Observed since:** 2026-10-24 16:34:56 EDT
>
> Independent reproduction on 2026-10-24: full just check monitor hamht3e10w03 failed only native::highlights_ref::listen::tests::run_listen_writes_id3_audio_on_success with Text file busy (os error 26) while running the fake  stub. An isolated 
> running 1 test
> listen: run sase listen render https://arxiv.org/abs/1706.03762 -e full -o /home/bryan/.cache/sase/tmp/agent-tmp/gh_bobs-org__bob-cli-ws15-261024_163356/bob-cli-listen-test-ok-2107760-0/attention_is_all_you_need.mp3
> test native::highlights_ref::listen::tests::run_listen_writes_id3_audio_on_success ... ok
>
> test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 3388 filtered out; finished in 0.01s passed on the unchanged tree. Same lib-test executable-stub ETXTBSY race already tracked here.

> **+1** by `bob-cli-pf.2.1.land` · 2026-11-22 20:47:06 EST
> **Observed since:** 2026-11-22 20:40:59 EST
>
> Triaged PROPOSED FOLLOW-UP from bob-cli-pf.2.1.3 note #1: native::highlights_ref::spotify::tests::short_links_resolve_through_validated_redirects and gmail_transport::{permission_and_partial_thread_failures_leave_only_successful_calls_applied,fake_injects_a_reply_between_preflight_and_the_frozen_batch} failed with Text file busy (os error 26) under full-suite load and passed in isolation on the same tree. Source audit on 3e480e4a finds new in-place executable writers at src/native/highlights_ref/spotify.rs:805 and tests/gmail_support/mod.rs FakeGog::new fs::write plus chmod. The established scratch/copy stub helper was not adopted there. Relayed phase evidence, not a fresh lander run; same remediation as this bead, separate from the gcal_ack fixed-sleep flake.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-5l: Lib test executable stubs exec with ETXTBSY under parallel cargo test --lib [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-6l.2.1.1][1] | Check if ETXTBSY/listen stub flake already tracks the capture percent_listen failures | 1 |
| read-by | [agent:bob-cli-87.7--1][2] | Need ETXTBSY flake tracker to cite for lib curl test failure | 1 |
| read-by | [agent:bob-cli-a2.15][3] | Confirm this existing task tracks the exact ETXTBSY lib test failure from just check | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.5][4] | Need ETXTBSY task details for lib-stub-etxtbsy phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.land][5] | Confirm target task closures and new follow-up statuses after landing | 3 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.land][6] | Scope batch-8 flake phases for the successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][7] | Lander bob-cli-an.6 obsolescence sweep | 2 |
| read-by | [agent:bob-cli-r8.land][8] | Review new and highest-priority remaining task scopes for the next burn-down | 1 |
| read-by | [agent:bob-cli-re.2][9] | Need task scope for executable-stubs phase | 1 |
| read-by | [agent:bob-cli-re.land][10] | Confirm close evidence for epic landing | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-6l.2.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-87.7.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-a2.15/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-r8.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.2/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-re.land/README.md

<!-- sase:referenced-by:end -->
