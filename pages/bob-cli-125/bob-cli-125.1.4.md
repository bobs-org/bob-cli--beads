# Bead: bob-cli-125.1.4 — Split bob-cli CI by compiler memory and give macOS its own lane

[Bead Pages](../README.md) / [bob-cli-125.1](bob-cli-125.1.md) / bob-cli-125.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-125--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.md) · **Assignee:** `bob-cli-125.1.4` · **Size:** medium
**Created:** 2026-12-21 21:02:48 EST · **Closed:** 2026-12-22 05:02:01 EST
**Plan:** [202612/shorter\_ci\_waits.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/shorter_ci_waits.md)

## Description

bob-lanes: keep the two large library builds from overlapping, stop cancelling Linux runs, and give macOS a separate workflow.

## Notes

[2026-12-22T04:41:55Z · bob-cli-125.1.1--2] Resource problem handed over from bob-cli-125.1.1, run 50954699437 (branch ci/full/bob-cli-125.1.1, tree 308a6f6b, same files as master 6ba5590d). test (ubuntu-latest) with the extra tools failed 3 of 3 times without running a test. Attempt 1 (02:31:33Z to 02:35:47Z): exit 143 plus 'The runner has received a shutdown signal', 2m42s into compiling. Attempt 3 (04:24:43Z to 04:28:24Z): exit 143, 2m11s into compiling; this log has no shutdown message. Both were compiling bob-obsidian with debug info 2 in one cargo test --workspace. The logs hold no memory samples, so running out of memory is likely but not proven. Attempt 2 (02:46:56Z to 03:32:11Z): 'Install full-test tools' used the whole 45m job limit downloading texlive from azure.archive.ubuntu.com (32 MB took over 3 minutes); attempt 3 installed the same packages in about a minute. The tool install needs its own step limit or a cache, because every full: true Linux job in the split will repeat it. When the split lands, a green ci/full run is the first CI proof of the zsh, pandoc, poppler and TeX tests.

[2026-12-22T05:40:58Z · bob-cli-125.1.2--2] More exit 143 evidence, from the bob-cli-125.1.2 gate on 59e2e985: run 50971965518, job 157359267241, test (ubuntu-latest), 2026-12-22. cargo test started 04:26:43Z, bob-obsidian began compiling 04:26:44Z, and "The runner has received a shutdown signal" came at 04:28:58Z, then exit 143. lint, package and macOS passed in the same run. The job's annotation says only "Process completed with exit code 143", without the shutdown message.

[2026-12-22T06:17:55Z · bob-cli-125.1.4] Linux half measured, run 50986526745 (ci/full/bob-cli-125.1.4, snapshot ceb8f4ff on f79ac433, extra tools installed). unit 7m15s, cli 11m24s, integration 6m23s, clippy 7m20s with one cargo job, package 2m14s. At most one bob_cli compile ran at a time in every job. Peak runner memory: 12.2 of 15.6 GiB (library test build), 8.8 or less elsewhere, no swap. Alone, rustc peaked at 7.6 GiB for the library and 11.4 GiB for its test build, so the old cargo test --workspace could ask for about 19 GiB; master run 50984394637 died that way (exit 143, runner shutdown signal, 2m13s into compiling the same source). integration failed 2 tests: copied_binary_rejects_facts_* in gmail_list_cache and ref_cache, Text file busy. Cause: tests/support/vault_cache.rs copy_binary used fs::copy; it now uses exec_stub::copy_executable_stub like the other test helpers. Rerun on the fixed tree: CI 50988797292, macOS 50988797328.

[2026-12-22T06:29:20Z · bob-cli-125.1.4] Local just check with one cargo job passed in 21m53s (peak 12.0 GiB for one compile). Linux inventory: all 17,050 tests of old-layout run 50968333268 still run, in the same 54 targets, once each; 51 more come from newer commits. The Text file busy failure could not be reproduced on athena: 156 stress runs of the old and of the fixed test binaries, 0 failures each. The copy_binary fix rests on the CI error and the mechanism documented in tests/exec_stub/mod.rs, not on a reproduction.

[2026-12-22T07:15:31Z · bob-cli-125.1.4--1] Linux half green, CI run 50988797292 (ci/full, extra tools, cold cache; https://github.com/bobs-org/bob-cli/actions/runs/50988797292). Job wall times: unit 8m06s, cli 13m21s, integration 6m47s, package 3m09s, lint 15m09s. Peak runner memory 12.0 of 15.3 GiB in unit (library test build), 9.1 or less elsewhere, no swap, never two bob_cli compiles at once. lint missed the 12 min target: Clippy with one cargo job 8m07s, then script checks 6m23s, of which about 2.5 min is highlights_coordination_acceptance building bob through cargo run. The script checks now have their own job, scripts, in ci.yml and ci-gate.json. Offline checks and docs-check pass on that layout. macOS run 50988797328: integration started 07:08:49Z, unit never got a runner. unit runs instead from throwaway branch ci/unit/bob-cli-125.1.4 (macOS 50998181140, CI 50998181090), same Rust source.

[2026-12-22T08:43:04Z · bob-cli-125.1.4--2] macOS measured, cold cache, arm64. unit 32m34s (Clippy 12m09s with one cargo job, bob build 5m40s, library test build 11m37s, tests 2m12s, presenter rerun 12s), peak 5.8 of 7.0 GiB plus 0.9 GiB swap: https://github.com/bobs-org/bob-cli/actions/runs/50998181140. integration 27m01s (cli build 7m33s, cli tests 12m38s, integration tests 5m30s), peak 5.6 GiB, no swap: https://github.com/bobs-org/bob-cli/actions/runs/50988797328 (that run is red only because its unit job never got a runner). Never two bob_cli compiles at once. No compile took over 15 min, so no step 6 probe was needed. Before: one macOS test job, 63m24s, run 50954699437 attempt 2. macOS inventory against 6ba5590d: 54 targets in both, 16,992 names before, 17,105 now, the 10 serial presenter cases still run; the 9 missing names were removed by d68ca210 (8) and 7b06d795 (1).
Linux with the final layout (scripts split from lint), no extra tools, run 50998181090: lint 6m46s, scripts 7m05s, unit 8m15s, cli 8m16s, integration 5m53s, package 3m23s; all under the 12 min target.
Release dry run on master 37688262 plus this change, snapshot bf6b89bf, branch ci/release/bob-cli-125.1.4: Release 51009544218, CI 51009544293 (green), macOS 51009544205. In the Release run all six Linux jobs passed with full: true (slowest cli 10m35s, peak 12.1 GiB in unit), each checked out bf6b89bf, and unit, cli and integration all ran Install full-test tools. The four macOS jobs were still waiting or running at 03:42 EST.
Local on the same tree: cargo fmt, just lint and all three Linux lanes passed (17,120 tests, 54 targets, 0 failed); just docs-check passed.

[2026-12-22T10:01:44Z · bob-cli-125.1.4--3] Release dry run finished, snapshot bf6b89bf on master 37688262. Release https://github.com/bobs-org/bob-cli/actions/runs/51009544218: all six Linux jobs and both macOS jobs passed on bf6b89bf (macos / unit 20m09s, macos / integration 28m19s). preview started 09:38:25Z, 6 seconds after the last platform job ended; release and binaries were skipped. preview itself FAILED, so the run is red; see the follow-up note, the cause is older than this phase. The direct runs were not displaced: CI https://github.com/bobs-org/bob-cli/actions/runs/51009544293 green, macOS https://github.com/bobs-org/bob-cli/actions/runs/51009544205 green (unit 34m36s; integration 22m09s on attempt 2, attempt 1 never got a runner). Over three macOS samples: unit 20m09s to 34m36s, integration 22m09s to 28m19s, peak 5.8 of 7.0 GiB plus 1.0 GiB swap, never two bob_cli compiles at once, longest compile Clippy at 14m31s, which is close to the 15 min threshold. Same 9 missing test names as note 6, no new ones. Missed target: cli with the full Linux tools took 13m21s in one run and 10m35s in the other, against 12 min. docs/develop/ci.md now shows ranges. Workspace fast-forwarded to 53dada3f (no overlap, Rust only); docs-check, check-release-tools, tools/ci tests, gate tests, actionlint and fmt pass there. The Rust lanes were last run on 37688262. The branches ci/full, ci/unit and ci/release/bob-cli-125.1.4 are deleted.

[2026-12-22T10:01:50Z · bob-cli-125.1.4--3] PROPOSED FOLLOW-UP: preview in release.yml always fails on ci/release/** scratch branches when there is a version to bump. It ends with integrate_bump.py --dry-run --branch master, which refuses a planned SHA that is not an ancestor of origin/master ("history was rewritten"); a scratch commit never is. Added by 14d02c19 on 2026-12-06; the last scratch rehearsals were on 2026-10-21, so run 51009544218 is the first to hit it. The version and changelog preview before that check worked (bob-obsidian 0.10.0 to 0.11.0). Real releases and dry runs of master are not affected. Suggested fix: in preview only, skip the merge-back check and say so in the summary when the planned SHA is not on origin/master; keep the refusal in release, as decisions:release-bumps-merge-back requires. This phase only documented it in docs/develop/releases/test-release-workflow-changes.md, under If it goes wrong; remove that paragraph with the fix.

## Dependencies

- **Depends on:** [bob-cli-125.1.1](bob-cli-125.1.1.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-125.1.2](bob-cli-125.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-125.1.6](bob-cli-125.1.6.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-125.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.4.md) | [bob-cli-125.1.4](bob-cli-125.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`8c433fe`](https://github.com/bobs-org/bob-cli/commit/8c433fe21706fd1b5aa35717a7b7e09be590222b) | ci: split tests by compiler memory and give macOS its own workflow | [bob-cli-125.1.4](bob-cli-125.1.4.md) | 2026-12-22 05:02:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-125.1.2--2][1] | Is the exit 143 Linux shutdown already in this phase's scope and notes? | 1 |
| read-by | [agent:bob-cli-125.1.4--3][2] | Finish the phase: check acceptance criteria and earlier notes on the release dry run | 1 |
| read-by | [agent:research.bob-cli-13a.gem][3] | Read phase notes on bob-mac-capture CI speed and prior CI wait beads | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.2.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-125.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
