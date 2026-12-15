# Bead: bob-cli-l5 — Ack external Google Calendar events (bob gcal ack)

[Bead Pages](../README.md) / bob-cli-l5

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1c2.md) · **Assignee:** `bob-cli-l5.land`
**Created:** 2026-11-12 16:39:07 EST · **Closed:** 2026-11-15 14:14:09 EST
**Plan:** [202611/gcal\_external\_event\_ack.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gcal_external_event_ack.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/gcal_external_event_ack.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gcal_external_event_ack.md

<!-- sase:links:end -->

## Description

Every external Google Calendar event bound for an Event Task is asked about once through a one-key `bob gcal ack` review queue; until acked (or noted) its open row wears a hard-to-miss Bob-owned warning tag, sync keeps creating rows regardless, and a weekly vault chore drives the sweep.

## Notes

[2026-11-13T04:45:04Z · bob-cli-kx.2.1.land] DISCOVERED ISSUE: (from bob-cli-kx.2.1.land; proposed by bob-cli-kx.2.1.7 note #1 and bob-cli-l5.3.1.2 note #1) sase/memory/glossary/event-ack.md, added in b6ed0e59 (bob-cli-l5.1), has no YAML front matter. On master 1863b39b, just docs-check fails at its generated-drift stage with 'bob-docs: error: .../sase/memory/glossary/event-ack.md: memory strand has no front matter' (exit 2), and just docs-gen fails the same way. Until it is fixed, every epic's docs-gen/docs-check gate is blocked. Phase bob-cli-l5.4 (glossary) is the natural owner; republish the strand through the memory-write flow.

[2026-11-13T07:21:36Z · bob-cli-l5.3.1.land] DISCOVERED ISSUE: bob-cli-l5.3.1 landing triage corroborates phase .2 note #1, .3 note #2, and .4 note #1: docs-gen/docs-check reject glossary:event-ack for missing front matter on clean bases 1863b39b and 307616ae. This is the l5.1-created strand already tracked in this epic note #1; l5.4 owns the authorized glossary repair. No duplicate task, no child-CLI memory edit. The three independent proposals were reviewed in full; not a fresh lander docs execution.

[2026-11-13T22:37:22Z · 1c9] DISCOVERED ISSUE: macOS CI 'Lint macOS-only targets' (just lint) fails to compile on master 21d12f23 (run 43513864920, test (macos-latest)) with error[E0425] cannot find function ptsname_r in crate libc at src/native/gcal/ack.rs:2854 (session_tests::open_pty_pair, #[cfg(all(test, unix))]). libc 0.2.186 exposes ptsname_r only for Linux-like targets, not Apple. tests/gcal_ack_tty.rs:86 (open_master, #![cfg(unix)]) has the same call and will fail next once the lib test target compiles. Both were added by 307616ae (bob-cli-l5.3.1.3). Remedy: an Apple-safe PTY slave-name lookup (e.g. a cfg(target_os="macos") branch using ioctl TIOCPTYGNAME or a local extern ptsname_r decl), shared by both helpers, then watch the exact-SHA macOS CI run. The other hard macOS lint error in that run, the dead desktop_notify::command_on_path, is unrelated (bob-cli-kx.3.1.4) and is being planned separately.

[2026-11-14T14:31:37Z · dz] DISCOVERED ISSUE (agent dz, 2026-11-14, while unblocking the release for bob-cli-kx.5): note #3's ptsname_r compile error is FIXED in dz's commit on top of master 9a6013a2. A shared pty_slave_path helper in ack.rs session_tests and tests/gcal_ack_tty.rs uses ioctl TIOCPTYGNAME on macOS and ptsname_r elsewhere; macOS 'Lint macOS-only targets' now passes (CI https://github.com/bobs-org/bob-cli/actions/runs/43598958555). With the build fixed, the l5 tests now RUN on macos-latest for the first time, and 9 fail deterministically there while passing on Linux: (1) all 7 tests in tests/gcal_ack_tty.rs panic at :65 'tcgetattr left -1 right 0' because spawn_pty_mode calls attrs_of(master.as_raw_fd()) on the PTY *master*, and macOS rejects termios calls on a master fd (read attrs from the slave, or open the slave path in the parent); (2) ack.rs session_tests guard_restores_exact_settings_on_drop fails 'suspend restores cooked mode' and guard_restores_after_panic_unwind fails 'unwind still restores the terminal'. same_settings(before, after) is false on macOS after RawGuard restores the saved termios. That is either a strict comparison of fields macOS normalizes on tcsetattr (speeds, cflag bits) or a real restore gap on the Mac, where Bryan runs bob gcal ack; it needs a look on the Mac before it is waved off as test-only. These 9 block the release train on macOS alongside bob-cli-l9 and bob-cli-kl.

[2026-11-15T19:13:30Z · e8--code] Note #4 fixed: the 9 macOS-only ack failures are resolved. Root causes (verified with Python termios probes on the Mac, 2026-11-15): (1) XNU sets kernel-owned PENDIN (0x20000000, retype-pending-input) in c_lflag on any raw-to-cooked transition, so a RawGuard that restores exactly what it saved still reads back with PENDIN set — test-only, Linux never sets it; (2) macOS tcgetattr on a PTY master fails with ENOTTY until the slave has been opened at least once, so spawn_pty_mode reading 'before' from the master died at line 65. Files changed (production RawGuard untouched): tests/gcal_ack_tty.rs — open the slave in the parent (O_RDWR|O_NOCTTY|O_CLOEXEC), read 'before' from the slave fd, keep it open across fork (parent closes after fork; child closes its copy after opening its own slave so the master never sees a fully-closed slave/EIO), mask PENDIN in TermAttrs, document the master-side read; src/native/gcal/ack.rs session_tests only — same_settings masks c_lflag & !PENDIN plus a settings_diff XOR helper on all four assert sites. Verification: on the Mac (cold build) all 5 native::gcal::ack:: lib tests, all 7 gcal_ack_tty tests, and all 39 gcal_ack tests pass; scratch dirs removed. Linux: cargo fmt --check green, just lint green (761 advisory warnings only), full cargo test --workspace --no-fail-fast green (42 suites, 0 failures). Notes #1-#2 resolved earlier (glossary event-ack front matter present); #3 fixed by 11abff0b. l5.5 release-train follow-ups live under bob-cli-l9 and bob-cli-kl. Bryan waived the published-release gate (2026-11-15): the command works where run; apollo has no gcal OAuth client (expected), Mac and athena report empty ack queues. -r Closeout: record note-4 fix with root causes, files, and macOS/Linux verification evidence

[2026-11-15T19:14:09Z · e8--code] Epic complete: phases l5.1-l5.4 were closed; l5.5 just closed with the weekly reminder row live in ~/bob/gtd_daily.md (vault-synced, clean reconcile dry run) and all 9 macOS-only ack test failures fixed and verified on the Mac (5 lib + 7 tty + 39 ack green) and Linux (just all: fmt, lint, 42-suite workspace tests green). Epic note #4 resolved; notes #1-#3 resolved earlier. Release-train redness is tracked under bob-cli-l9/bob-cli-kl; Bryan waived the published-release gate. Land agent bob-cli-l5.land no longer running; closing per Bryan's explicit request. v2 display-surface follow-up is bob-cli-l4.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-l5.1](bob-cli-l5.1.md) | gcal.ack journal kind, ack fold, and the external classifier | ✓ closed | medium | 2026-11-12 | 1 | 1 |
| [bob-cli-l5.2](bob-cli-l5.2.md) | Unacked row tag reconciliation and sync/list surfaces | ✓ closed | medium | 2026-11-12 | 1 | 1 |
| [bob-cli-l5.3](bob-cli-l5.3.md) | The bob gcal ack command | ✓ closed | large | 2026-11-12 | 0 | 0 |
| [bob-cli-l5.4](bob-cli-l5.4.md) | Docs, decision record, and glossary | ✓ closed | medium | 2026-11-12 | 1 | 1 |
| [bob-cli-l5.5](bob-cli-l5.5.md) | Weekly reminder row at rollout | ✓ closed | small | 2026-11-12 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l5: Ack external Google Calendar events (bob gcal ack) [closed]"]
    n1["bob-cli-l5.1: gcal.ack journal kind, ack fold, and the external classifier [closed]"]
    n2["bob-cli-l5.2: Unacked row tag reconciliation and sync/list surfaces [closed]"]
    n3["bob-cli-l5.3: The bob gcal ack command [closed]"]
    n4["bob-cli-l5.3.1: Complete the Google Calendar ack command [closed]"]
    n5["bob-cli-l5.3.1.1: Share event selection, note editing, and preview services [closed]"]
    n6["bob-cli-l5.3.1.2: Implement the ack queue and noninteractive command forms [closed]"]
    n7["bob-cli-l5.3.1.3: Implement the one-key review session [closed]"]
    n8["bob-cli-l5.3.1.4: Finish stale notices, doctor diagnostics, and CLI verification [closed]"]
    n9["bob-cli-l5.4: Docs, decision record, and glossary [closed]"]
    n10["bob-cli-l5.5: Weekly reminder row at rollout [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n3 --> n4
    n4 --> n5
    n4 --> n6
    n4 --> n7
    n4 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n2
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n9
    n3 -.-> n10
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-l5.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.1/README.md) | [bob-cli-l5.1](bob-cli-l5.1.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.2/README.md) | [bob-cli-l5.2](bob-cli-l5.2.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.3.1.1/README.md) | [bob-cli-l5.3.1.1](bob-cli-l5.3.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.3.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.3.1.2/README.md) | [bob-cli-l5.3.1.2](bob-cli-l5.3.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.3.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.3.1.3/README.md) | [bob-cli-l5.3.1.3](bob-cli-l5.3.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.3.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-l5.3.1.4.md) | [bob-cli-l5.3.1.4](bob-cli-l5.3.1.4.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.3.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-l5.3.1.land.md) | [bob-cli-l5.3.1](bob-cli-l5.3.1.md) | 2 |
| [bbugyi200.athena.bob-cli-l5.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.4/README.md) | [bob-cli-l5.4](bob-cli-l5.4.md) | 1 |
| [bbugyi200.athena.bob-cli-l5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.land/README.md) | [bob-cli-l5](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`b6ed0e5`](https://github.com/bobs-org/bob-cli/commit/b6ed0e597395ee22d8276d1c6063c96afec2e047) | feat(gcal): add ack journal and event classifier | [bob-cli-l5.1](bob-cli-l5.1.md) | 2026-11-12 17:38:48 EST |
| bob-cli | [`8adc1be`](https://github.com/bobs-org/bob-cli/commit/8adc1bee41985181660580164b6cad9f57fab673) | feat(gcal): reconcile the unacked row tag and surface ack warnings | [bob-cli-l5.2](bob-cli-l5.2.md) | 2026-11-12 20:22:12 EST |
| bob-cli | [`7b6eb11`](https://github.com/bobs-org/bob-cli/commit/7b6eb119e64a8477b84037322eeeaeb9569bf4ce) | feat(gcal): share note selection, editing, and preview services | [bob-cli-l5.3.1.1](bob-cli-l5.3.1.1.md) | 2026-11-12 21:48:27 EST |
| bob-cli | [`1863b39`](https://github.com/bobs-org/bob-cli/commit/1863b39b0c6accf8d12f83f223b729c0191afdaf) | feat(gcal): add external event ack CLI | [bob-cli-l5.3.1.2](bob-cli-l5.3.1.2.md) | 2026-11-12 23:04:23 EST |
| bob-cli | [`307616a`](https://github.com/bobs-org/bob-cli/commit/307616aea9167577805a8e525dc4dd0ea0f9190d) | feat(gcal): add one-key ack review session \[bob-cli-l5.3.1.3\] | [bob-cli-l5.3.1.3](bob-cli-l5.3.1.3.md) | 2026-11-13 00:41:28 EST |
| bob-cli | [`6bcc97a`](https://github.com/bobs-org/bob-cli/commit/6bcc97aeae39c13197755e1e482c90d740cc5479) | feat(gcal): add ack diagnostics and stale notices | [bob-cli-l5.3.1.4](bob-cli-l5.3.1.4.md) | 2026-11-13 02:07:55 EST |
| bob-cli | [`cb10892`](https://github.com/bobs-org/bob-cli/commit/cb10892f8fc200272a91db538bb51940981e8961) | fix(gcal): repair ack queue and terminal edge cases | [bob-cli-l5.3.1](bob-cli-l5.3.1.md) | 2026-11-13 03:37:03 EST |
| bob-cli--plans | [`bob-cli--plans@b34a983`](https://github.com/bobs-org/bob-cli--plans/commit/b34a983a4fbb6bb513632935026faa221cf1b777) | docs(plans): mark gcal ack CLI plan complete | [bob-cli-l5.3.1](bob-cli-l5.3.1.md) | 2026-11-13 03:37:59 EST |
| bob-cli | [`b68af01`](https://github.com/bobs-org/bob-cli/commit/b68af013d1fc403460d988c92b72fe4265767c43) | docs(gcal): document external event acknowledgements | [bob-cli-l5.4](bob-cli-l5.4.md) | 2026-11-13 03:57:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:dz][1] | Check whether the macOS ptsname_r release blocker gating kx.5 is owned or being fixed | 2 |
| read-by | [agent:e8--code][2] | Closeout: verify epic and phase status before closing | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.e8.md

<!-- sase:referenced-by:end -->
