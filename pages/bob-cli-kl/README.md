# Bead: bob-cli-kl — subprocess\_runner detached-grandchild pipe-drain tests intermittently miss the truncation flag under full just check

[Bead Pages](../README.md) / bob-cli-kl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +12
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-kj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kj.land.md) · **Size:** large
**Created:** 2026-11-11 19:13:44 EST · **Closed:** 2026-11-18 18:08:43 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kf.5][1] | Phase that added the bounded-drain runner and these two tests (commit 7b3f3512) |
| related | [bead:bob-cli-l2][2] | Both failures sit in the same red master lib suite blocking the release train; kl is the flaky sibling, l2 the deterministic one |
| related | [bead:bob-cli-n6][3] | Same red macos-latest master job; kl owns the setsid pipe-drain pair |
| related | [bead:bob-cli-n9][4] | Pipe-drain portability also needs the macOS CI job to finish |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kf/bob-cli-kf.5.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l2/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-n6/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-n9/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-kj.3 (note #2) and triaged by the bob-cli-kj land agent. Not
caused by bob-cli-kj: the tests come from closed epic bob-cli-kf (commit 7b3f3512,
bead bob-cli-kf.5, "fix(subprocess): bound pipe draining and harden notify sleeps").

\## What fails

Two sibling unit tests in `src/native/subprocess_runner.rs` (`-p bob-obsidian --lib`)
fail together, intermittently, under a full `just check`:

- `native::subprocess_runner::tests::run_bounds_pipe_drain_when_detached_grandchild_holds_output`:
  `output.stderr` lacks "output truncated".
- `native::subprocess_runner::tests::raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output`:
  `output.output_incomplete` is false.

Both run `sh -c 'setsid sleep 8 & echo $!; exit 0'` and expect the inherited stdout
pipe to stay open past `PIPE_DRAIN_GRACE` (2 s), so the runner reports incomplete
output. When they fail, the drain apparently saw EOF within the grace period, as if
the detached `sleep 8` never held the pipe or exited early.

\## Observations

- bob-cli-kj.3 phase (2026-11-11): `just check` lib target 6645 passed / 2 failed
  (these two), exit 101. The same two passed on clean HEAD in isolation (2.01 s).
- bob-cli-kf.land (2026-11-11): recorded the same pair as a transient drain flake that
  passed on rerun and on its final full run.
- bob-cli-kj.land (2026-11-11, master 3ba40fc5): full `just check` passed both.

That is roughly 2 failures in 4 or more full-suite runs, with none seen serially or in
isolation.

\## Where to look

The root cause is not confirmed. Candidates: whether `setsid` forks (and the parent
exits) before `sleep` inherits the fd under load; another parallel lib test that kills
process groups or reaps children (`kill -KILL`, `waitpid(-1)`) and so ends the
detached sleep; and the timeout path versus the normal-exit path in `run`/`run_raw`
(lines ~105-145 and ~175-215). Make the tests deterministic without weakening the
bounded-drain contract. For example, have the fixture hold the pipe open
with a sentinel the test controls rather than racing a detached `sleep`.

---

\## Flake report

- **Test:** `src/native/subprocess_runner.rs::tests::run_bounds_pipe_drain_when_detached_grandchild_holds_output`
- **Repro:** `just check  (lib target; also cargo test -p bob-obsidian --lib native::subprocess_runner)`

Failed 1/1 in bob-cli-kj.3's full just check (6645 passed, 2 failed: both drain tests), transient in bob-cli-kf.land (passed on rerun), passed in bob-cli-kj.land's full just check at 3ba40fc5 and in isolation (2.01 s). Parallel-suite only; never seen serially.

## Notes

[2026-11-17T16:12:03Z · 1dh] 2026-11-17 triage: 92813d08 (2026-11-15, after the last +1) added sleep 0.1 so the setsid grandchild escapes before the process-group kill; no recurrence since, but that narrows the race with a delay rather than removing it.

[2026-11-18T06:48:07Z · bob-cli-n5.land] macOS facet (bob-cli-n5.land, 2026-11-18): on master the pair fails deterministically on macos-latest, not intermittently: both completed macOS test jobs, runs 43790156081 (fc3d6eb4) and 44227364061 (2f14eef5), fail run_bounds_pipe_drain_when_detached_grandchild_holds_output (stderr lacks 'output truncated') and raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output (output_incomplete false), while ubuntu passes. The fixture runs sh -c 'setsid sleep 8 & ...'; macOS ships no setsid(1), so the grandchild never holds the pipe there. Together with the Linux full-suite race (narrowed, not removed, by 92813d08's sleep 0.1), this keeps master macOS CI and the release train red. Selected for the T4 backlog epic.

[2026-11-18T23:08:43Z · bob-cli-n7.land--a] Closed on exact-tree evidence: both Linux job 135170175253 and macOS job 135170175416 in run 44408541155 at snapshot 2dfbcb85d861f5f73ef6da8b059f7e6b25651ade pass run_bounds_pipe_drain_when_detached_grandchild_holds_output and raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output. The portable Python os.fork/os.setsid fixture avoids setsid(1), holds the pipe until the explicit release sentinel, verifies holder reaping, and passes the assertion-unwind and early runner-spawn-failure cleanup tests on macOS. ToolRun 8f15360328bae95b3bd7f3c22554a77f reports just check exit 0 in 8m33s.

## +1 Evidence

> **+1** by `bob-cli-k3.6.1.land` · 2026-11-11 22:13:05 EST
> **Observed since:** 2026-11-11 22:03:16 EST
>
> Landing bob-cli-k3.6.1, triaging phase bob-cli-k3.6.1.2 note #2: its full just check missed truncation in the detached-grandchild pipe-drain tests, while isolated reruns passed on the same tree and clean master. Same nodes/root behavior as this existing report; no album source overlap. Independent phase evidence relayed, not a new lander full-suite reproduction.

> **+1** by `bob-cli-kq.land` · 2026-11-12 08:26:30 EST
> **Observed since:** 2026-11-12 08:05:10 EST
>
> Landing bob-cli-kq, triaging PROPOSED FOLLOW-UP from bob-cli-kq.4 (note #1) and bob-cli-kq.5 (notes #2, #4): three separate full just check runs on 2026-11-12 (kq.4 tree; kq.5--1 tree, 6713 passed / 2 failed; kq.5--2 recovery tree, tool run 8e18735080f6015c56939df7ca91e0cf) failed only run/raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output under parallel load; isolated native::subprocess_runner::tests reruns passed 6/6 each time (about 4 s). None of the kq phases touched subprocess_runner. The lander's own full just check on master c1e28399 plus landing edits passed both. Phase evidence relayed, not a new lander reproduction.

> **+1** by `dp` · 2026-11-12 15:49:55 EST
> **Observed since:** 2026-11-12 15:16:57 EST
>
> Independent repro on master b04120b0 (workspace bob-cli_19, Linux): 'cargo test --lib subprocess_runner::tests::raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output' flipped FAILED/ok/ok across three consecutive runs on an unchanged tree (failure asserts output.output_incomplete at subprocess_runner.rs:488, finishing in 0.01s vs 2.02s on passing runs). Reproduces as a single-test invocation, not only under full just check load.

> **+1** by `bob-cli-l3.land` · 2026-11-12 19:13:29 EST
> **Observed since:** 2026-11-12 19:03:58 EST
>
> Independent l3 landing audit of exact-SHA b7f74b58 macOS CI job 131547552217 in run 43322752069: raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output fails output.output_incomplete at :488, and run_bounds_pipe_drain_when_detached_grandchild_holds_output lacks output truncated at :462. Both pass in the Linux job on the same SHA. Same node pair/signature as this task; no local rerun or new frequency claim. This supplements l3.1 note #2, whose own run passed the flake. https://github.com/bobs-org/bob-cli/actions/runs/43322752069/job/131547552217

> **+1** by `bob-cli-kx.2.1.land` · 2026-11-12 23:44:27 EST
> **Observed since:** 2026-11-12 23:07:11 EST
>
> Land-agent corroboration for bob-cli-kx.2.1 (proposed by phase bob-cli-kx.2.1.2 note #1): on master 1863b39b, full parallel just check failed native::subprocess_runner::tests::raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output (panicked at src/native/subprocess_runner.rs:488), then the same test passed alone with cargo test --lib on the unchanged tree. Gmail archive changes do not touch subprocess_runner.

> **+1** by `bob-cli-l5.3.1.land` · 2026-11-13 02:21:17 EST
> **Observed since:** 2026-11-13 02:09:34 EST
>
> bob-cli-l5.3.1 landing corroboration: terminal phase .3 note #3 and diagnostics phase .4 note #3 report the two subprocess_runner pipe-drain tests failing under parallel suite load then passing unchanged in isolation; .4 also records a full-library rerun passing both (6863 passed, only gcal-l2 failed, 3 ignored). Reviewed those independent phase notes; this is relayed phase reproduction, not a fresh lander suite run. Same test pair and signature as this task; no new task.

> **+1** by `ds--code` · 2026-11-13 10:10:45 EST
> **Observed since:** 2026-11-13 07:57:51 EST
>
> Observed while classifying the primary check: the full bob-obsidian lib suite failed native::subprocess_runner::tests::run_bounds_pipe_drain_when_detached_grandchild_holds_output (assertion at subprocess_runner.rs:462 that stderr contains output truncated). Immediately running cargo test -p bob-obsidian --lib run_bounds_pipe_drain_when_detached_grandchild_holds_output on the unchanged checkout passed both raw_run and run variants (2/2, 2.02 s). This matches the existing parallel-load pipe-drain flake; album work does not touch subprocess_runner.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:38:36 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land: just check on bob-cli 01ab0767 failed native::subprocess_runner::tests::{run,raw_run}_bounds_pipe_drain_when_detached_grandchild_holds_output under full-suite load; both pass on a focused rerun.

> **+1** by `bob-cli-lc.land` · 2026-11-13 15:56:17 EST
> **Observed since:** 2026-11-13 15:26:42 EST
>
> Proposed by bob-cli-lc.8 (note #3): raw_run_bounds_pipe_drain failed once in the full just check run on 2026-11-13 during a docs-only phase, then passed on a clean-tree retry.

> **+1** by `1cd--code` · 2026-11-14 06:47:30 EST
> **Observed since:** 2026-11-14 05:28:59 EST
>
> Current `just check` on the approved subprojects-catalog branch failed native::subprocess_runner::tests::raw_run_bounds_pipe_drain_when_detached_grandchild_holds_output at subprocess_runner.rs:488 under the full parallel workspace run. The immediate isolated rerun on the unchanged tree passed (1/1, 2.01 s), matching this tracked suite-load pipe-drain flake; project-catalog changes do not touch subprocess_runner.

> **+1** by `dz` · 2026-11-14 09:30:52 EST
> **Observed since:** 2026-11-14 07:59:55 EST
>
> Independent repro 2026-11-14 (agent dz, unblocking the release for bob-cli-kx.5): both pipe-drain tests failed on BOTH runners of exact-SHA CI https://github.com/bobs-org/bob-cli/actions/runs/43598958555 (macos-ci-check snapshot 41ce39f4 = master 575f9e66 + gcal fixes), and run_bounds_... failed again in a local full just check on master 9a6013a2. LIKELY ROOT CAUSE (code-read, not yet proven): run()/run_raw() call kill_stragglers() as soon as the sh leader exits, which SIGKILLs the whole process group (subprocess_runner.rs ~L256). The script 'setsid sleep 8 & echo $!; exit 0' races: under load the backgrounded child has not yet called setsid() when the leader exits, so it dies with the group, the pipe hits EOF inside PIPE_DRAIN_GRACE, and no truncation is reported. SEPARATE DETERMINISTIC macOS CAUSE: macOS ships no setsid binary (verified on the Mac: command -v setsid -> missing), so on macos-latest the background command fails immediately and both tests can never pass there. A fix needs a portable detach that is guaranteed complete before the leader exits (e.g. perl/python POSIX::setsid plus a marker the parent waits for). This now blocks the release train on macOS too, so it is no longer just an occasional flake.

> **+1** by `bob-cli-lk.3.1.land` · 2026-11-14 20:13:26 EST
> **Observed since:** 2026-11-14 20:06:33 EST
>
> Landing bob-cli-lk.3.1 triage of phase bob-cli-lk.3.1.4 note #3: monitor 9r12q4vpf4ne exited 101 at native::subprocess_runner::tests::run_bounds_pipe_drain_when_detached_grandchild_holds_output (missing output truncated), then that test passed alone on the unchanged phase tree; gmail_sync reopen 7/7 passed. This relays independently observed phase evidence, not a fresh lander runtime reproduction. Epic commits b112a618, 78f9bdc9, 88fb9cb4, ff272bc6 do not modify subprocess_runner. Same node and behavior as this existing task; no new task.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kl: subprocess_runner detached-grandchild pipe-drain tests intermittently miss the truncation flag under full just check [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Check current existing trackers and planned conditional closures | 3 |
| read-by | [agent:bob-cli-kq.4][2] | Need confirm the existing tracker for the intermittently failing check test | 1 |
| read-by | [agent:bob-cli-kq.5--2][3] | Confirm the pipe-drain flake already tracked so this recovery can cite it | 1 |
| read-by | [agent:bob-cli-kq.land][4] | Check existing +1 reporters before corroborating | 2 |
| read-by | [agent:bob-cli-kx.3.1.land--5][5] | Confirm the exact second accepted baseline ID before classifying the just check result | 1 |
| read-by | [agent:bob-cli-n5.land][6] | Need kl scope for the T4 pipe-drain phase | 1 |
| read-by | [agent:bob-cli-n7.3--1][7] | Check bug bead state before deciding close on blocked macOS gate | 1 |
| read-by | [agent:bob-cli-n7.land][8] | Confirm source task status for n7 landing verification | 1 |
| read-by | [agent:bob-cli-n7.land--a][8] | Verify Linux and exact macOS proof for the portable pipe-drain regressions | 1 |
| read-by | [agent:dz][9] | Confirm duplicate of subprocess pipe-drain failures seen while unblocking kx.5 release | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kq.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kq.5.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kq.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n5.land.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.3.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-n7.land.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.dz/README.md

<!-- sase:referenced-by:end -->
