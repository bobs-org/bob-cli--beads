# Bead: bob-cli-2m — gkeep\_auth login\_missing\_email\_is\_a\_setup\_error panics with broken pipe writing stdin

[Bead Pages](../README.md) / bob-cli-2m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-2k.land` · **Size:** small
**Created:** 2026-09-29 15:15:50 EDT · **Closed:** 2026-10-26 08:22:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-bl][1] | Also a broken-pipe panic, but in a test helper writing a child's stdin; different root cause, adjacent symptom |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-bl/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead bob-cli-2k.4 (Help and docs for =x<N>!<M>), triaged by bob-cli-2k.land.

`tests/gkeep_auth.rs::login_missing_email_is_a_setup_error` failed once during a full `cargo test` run with a broken-pipe panic. It passed on retry, both with and without the phase's docs-only changes. It passed in the bob-cli-2k.land full run on master b3405bd (gkeep_auth: 11 passed).

Likely root cause (from reading the code): `run_login` (tests/gkeep_auth.rs:99-122) spawns `bob gkeep login` with piped stdin, then calls `child.stdin.take().write_all(stdin_text).expect("write stdin")`. In this test `gkeep.email` is not configured, so login exits 2 with a setup error without ever reading stdin. When the child exits and closes its stdin before the test writes, `write_all` returns EPIPE and `expect("write stdin")` panics. This is a timing race.

Fix: make `run_login` tolerate `ErrorKind::BrokenPipe` on the stdin write (ignore it, then assert on the exit status and stderr as today), or write stdin from a helper thread and ignore the write result. Keep asserting exit code 2, the `gkeep.email` hint, and `fake.call_count() == 0`. Check the other stdin-writing helpers in tests/gkeep_*.rs for the same pattern.

---

\## Flake report

- **Test:** `tests/gkeep_auth.rs::login_missing_email_is_a_setup_error`
- **Repro:** `cargo test --test gkeep_auth login_missing_email_is_a_setup_error`

1 failure (broken pipe panic at the stdin write) in one full cargo test run by bob-cli-2k.4; passed on retry with and without its docs-only changes. It passed again in the bob-cli-2k.land full run on master b3405bd. The failure is timing-dependent: the child exits on the missing gkeep.email setup error before the test writes stdin. Serial reproduction has not been attempted.

## Notes

[2026-10-26T12:22:03Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.land] Fixed in bob-cli c8573d78 (batch 11 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.4): run_login (tests/gkeep_auth.rs) and its sibling stdin writers run_fake (tests/gkeep_adapter.rs) and run_pull_pty (tests/gkeep_pull.rs) now tolerate ErrorKind::BrokenPipe on the stdin write and still fail on any other error. The exit-code, gkeep.email hint, and no-call assertions are unchanged. The phase proved the race deterministically and ran the test 50/50 sequential and 8/8 concurrent. Lander re-ran gkeep_auth on master 4ee76d11 (11/11 pass); no newer stdin-writing helper exists in tests/gkeep_*.rs; just check passed (exit 0).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2m: gkeep_auth login_missing_email_is_a_setup_error panics with broken pipe writing stdin [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.4][1] | flake root cause for gkeep stdin EPIPE phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.land][2] | Landing batch 11: verify target task scope before closing | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][3] | Batch-11 phase scope and baseline for the successor epic plan | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.25.cld][5] | Check whether gkeep_auth broken-pipe task is the same root cause as the uv-on-PATH doctor test failure | 1 |
| read-by | [agent:research.2f.cld][6] | Check whether the gkeep broken-pipe report shares a root cause with bob stats stdout EPIPE panic | 1 |
| read-by | [agent:research.31.cld][7] | Survey ready beads to assess loopable unattended work for a token-budget research report | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.25.cld/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.2f.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.31.cld/README.md

<!-- sase:referenced-by:end -->
