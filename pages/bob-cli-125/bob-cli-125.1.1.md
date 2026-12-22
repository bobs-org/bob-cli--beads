# Bead: bob-cli-125.1.1 — Make bob-cli CI able to pass again

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.1` · **Size:** medium
**Created:** 2026-12-21 21:02:47 EST · **Closed:** 2026-12-21 23:42:22 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

green: get the package under the cap and fix the failing macOS fixtures, agent tests and stale expectations.

## Notes

[2026-12-22T02:37:06Z · bob-cli-125.1.1] Package size: bob-obsidian 0.10.0 is 8,318,063 bytes (was 9,453,341 on master 42dfd969). Headroom is 1,119,121 bytes under the 9 MiB cap and 70,545 bytes under the 8 MiB warning. 257 files left the archive: 236 test-only .rs files and 21 fixtures. The only platform-named one is src/native/file_coordination/macos_tests.rs. package-check now fails on a packaged test-only file and on a missing shipped module for any platform.

[2026-12-22T02:37:30Z · bob-cli-125.1.1] Beyond the listed failures: ebf4c6ef documented existing_sase_block.machine in capture dry runs but never emitted it, which failed inline_machine_marker_readdresses_and_machine_clear_is_safe. Now emitted, in the capture output only; bob agents requests is unchanged. The lint failure in test_live.py did recur (runs 50927359094 and 50945376208): the fixture showed 87/235 for 0.08s while frames are at least 0.1s apart. It now stays 0.4s.

[2026-12-22T02:41:47Z · bob-cli-125.1.1] CI evidence, run 50954699437 on ci/full/bob-cli-125.1.1 (snapshot 712ed598, same files as this turn's commit): package passed in 3m47s, lint passed in 7m25s. test (ubuntu-latest) died with exit 143 and 'The runner has received a shutdown signal' 2m42s into compiling bob-obsidian, with no tests run. That is the known infrastructure failure, and its cause belongs to bob-lanes. GitHub refuses a job rerun while macOS is still queued. Local Linux: all test targets, just lint, fmt, check-scripts, check-release-tools and package-check pass.

[2026-12-22T02:41:53Z · bob-cli-125.1.1] PROPOSED FOLLOW-UP: just docs-check fails on master on the word budget of two pages mounted from bob-plugins (bob-ledger-tools.md 6,029/6,000 and bob-navigation-hotkeys.md 6,026/6,000). Not caused by this phase; bob-cli-122.5 recorded the same budget failure. just docs-build passes.

[2026-12-22T04:24:53Z · bob-cli-125.1.1--1] CI evidence, run 50954699437 attempt 2 (snapshot 712ed598; its tree 308a6f6b is identical to landed master commit 6ba5590d): test (macos-latest) PASSED in 63m24s (02:58:37Z to 04:02:01Z), 16,991 tests, 0 failed, including every local_links and carry test. test (ubuntu-latest) was cancelled at its 45m limit while apt was still downloading texlive in 'Install full-test tools' (32 MB took over 3 minutes from azure.archive.ubuntu.com); 'Run tests' was skipped, so no test ran. That is infrastructure, not a test failure. Linux without the extra tools passed on master run 50968333268 at 59e2e985, which contains 6ba5590d: 17,044 tests, 0 failed, 18m48s. Retry 2 of 2 started for the Ubuntu job only (attempt 3, job 157358373910).

[2026-12-22T04:41:48Z · bob-cli-125.1.1--2] CI evidence, run 50954699437 attempt 3 (Ubuntu job 157358373910, 04:24:43Z to 04:28:24Z): exit 143, 2m11s into compiling bob-obsidian, no test run. Same point as attempt 1 (2m42s into compiling). The extra tools installed in about a minute this time. That was retry 2 of 2, so no more retries here; passed to bob-cli-125.1.4. The Linux job with the extra tools has therefore never reached a test in CI for this phase.

[2026-12-22T04:42:22Z · bob-cli-125.1.1--2] Closed on this evidence. Landed as 6ba5590d on origin/master (tree 308a6f6b, identical to the CI snapshot 712ed598). CI run 50954699437: package passed in 3m47s, lint in 7m25s, test (macos-latest) in 63m24s with 16,991 tests and 0 failed, including every local_links test. Linux without the extra tools passed 17,044 tests on master run 50968333268 at 59e2e985, which contains 6ba5590d. NOT SHOWN BY CI: test (ubuntu-latest) with the extra tools never reached a test in 3 attempts (exit 143 while compiling twice, a slow texlive download once), so the Linux tests that need zsh, pandoc, poppler or TeX have no passing CI run. Local substitute: the exact CI command, cargo test --locked --workspace --no-fail-fast, with --nocapture on a clean checkout of 6ba5590d on athena, where those tools are installed: 16,983 passed, 0 failed, 6 ignored, in 9m30s. No test printed a missing-tool skip. The 6 ignored are marked so in source. bob-cli-125.1.4 has the resource problem and should produce the first green ci/full run. Remote branch ci/full/bob-cli-125.1.1 deleted and confirmed gone; no epic symbols remain.

## Dependencies

- **Blocks:** [bob-cli-125.1.4](bob-cli-125.1.4.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.1.md) | [bob-cli-125.1.1](bob-cli-125.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6ba5590`](https://github.com/bobs-org/bob-cli/commit/6ba5590ddb27f0965583c35277c5eea53cea3e01) | fix: repair CI and report a target's machine in capture dry runs | [bob-cli-125.1.1](bob-cli-125.1.1.md) | 2026-12-21 21:43:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-124--code][1] | Check that it already covers the CI failures seen on master | 1 |
| read-by | [agent:research.bob-cli-13a.gem][2] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-124.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
