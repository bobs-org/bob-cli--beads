# Bead: bob-cli-13b.3 — Stop macos-ci-check from repeating finished work

[Bead Pages](../README.md) / [bob-cli-13b](README.md) / bob-cli-13b.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-13a.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-13a.plan.md) · **Assignee:** `bob-cli-13b.3` · **Size:** medium
**Created:** 2026-12-22 13:25:31 EST · **Closed:** 2026-12-23 05:38:03 EST
**Plan:** [202612/mac\_ci\_wait\_loops.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_ci_wait_loops.md)

## Description

gate-reuse: rerun only the jobs that missed a Mac, join a run already testing the same files, and accept a green check after a clean rebase.

## Notes

[2026-12-23T07:48:31Z · bob-cli-13b.3] gate-reuse progress: all three changes are in both copies of macos-ci-check (byte-identical, cmp), with both offline suites and both docs/develop/ci.md pages. Uncommitted, carried by the monitor.
Verified offline: 121 of 121 tests in each repo; breaking each new rule one at a time makes a test fail (18 of 18). The clean-rebase cases use real git: each condition fails on its own, including a modify/delete conflict whose leftover tree equals the checked files. The other Mac script suites, check-release-tools, and docs-check over both docs trees pass (docs-check used the installed bob, BOB_BIN).
Verified live, read-only: the new lookup read 81 runs in 1.9s and matched runs 51277243789 and 51277228740, which test the same files side by side today; it picks the one that already has a Mac. Run 51172007094 attempt 2 shows that a rerun of two missed jobs keeps the green third one.
Also fixed: a signal during the snapshot push left the new runs uncancelled, and test_completed_run_waits_for_lagging_job_status allowed only 0.6 real seconds and failed on a busy host.
Beyond the plan: the clean-rebase rule also refuses files that already failed in another run, and a base is the newest origin/master commit that the snapshot or HEAD contains, so committed work can be rebased too.
Remaining: live precommit check, land both repos, --landed, settle bob-cli-ti, close.

[2026-12-23T07:48:45Z · bob-cli-13b.3] PROPOSED FOLLOW-UP: run the macos-ci-check offline suite in parallel — both check-scripts recipes run it serially, which took about 107s today, while the same 100 tests split over 8 processes took 21s. GateTests starts real processes and takes nearly all of the time.

[2026-12-23T09:55:16Z · bob-cli-13b.3--1] gate-reuse live precommit evidence. PASS: run https://github.com/bobs-org/bob-mac-capture/actions/runs/51279836411 (snapshot 6346cc56, base 300d4f81), exit 0 after 1h54m. It took three attempts to get a Mac; the finished scripts job kept its attempt 1 result (07:49-07:51 UTC) while only the macos job was rerun (09:04-09:43 UTC). REBASE REUSE: bob-mac-capture master then moved two commits to 16adfdce. After stash, fast-forward and pop, Scripts/macos-ci-check exited 0 in 4.7 s with 'a conflict-free rebase of a green snapshot gives exactly these files', printed the tested SHA and both bases, said nobody has tested the combined files, and pushed nothing. On the new bases (bob-cli 8a504caf, bob-mac-capture 16adfdce): 121 of 121 offline tests pass in each repo, the other five Mac script suites pass, just docs-check passes in both (with BOB_BIN set to the installed bob), and script and suite are byte-identical. The Mac docs-check first failed on a git lock in the shared bob-plugins cache clone while other docs checks were running, and passed when rerun. Remaining: land both repos, --landed, settle bob-cli-ti, close.

[2026-12-23T10:38:03Z · bob-cli-13b.3--2] gate-reuse is landed and verified. COMMITS on origin/master: bob-cli a8265681106b72d31c7b3d0983acd8c1531c330a, bob-mac-capture 9bd9fdb9f000e386e83206a982d57fa2543d4efa; script and suite are byte-identical on both masters. LANDED CHECK: Scripts/macos-ci-check --landed exited 0 after 37m; run https://github.com/bobs-org/bob-mac-capture/actions/runs/51303404940 is the master push of exactly 9bd9fdb9, attempt 1, with scripts and macos both green. The live precommit and clean-rebase evidence is in note 3. NOT SEEN LIVE, covered by offline tests only: joining a run that already tests the same files, and rerunning several missed jobs at once. BOB-CLI CI on a8265681 (run 51303318952) is red in lint only; scripts, cli, integration, unit and package pass. The one error is the unused import Neighbors at src/native/vault_block_merge/mod.rs:56. It is not from this change, which touches no Rust: master has failed on it since d9e410f80, it still fails at 9425a709, and it is already recorded on bob-cli-13q.1, where the bob-cli-13p closeout has offered to fix it. bob-cli-ti is closed with this evidence; AGENTS.md is unchanged (rule_text = no). epic-symbols: none.

[2026-12-23T10:39:35Z · bob-cli-13b.3--2] Correction to the close note, which left out bob-cli's macOS workflow. On a8265681 (run 51303318957) the unit job failed in "Lint macOS-only targets", before any test ran, on the same unused Neighbors import. The integration job was still running when this was written, so that run has no result to report. No Rust source, test or workflow file mentions macos-ci-check, so this change cannot affect either job. Older red macOS runs on master have other causes: 51285970031, 51281717026 and 51134857682 never got a Mac (bob-cli-13f), and 51271492978 failed one test (next note).

[2026-12-23T10:39:43Z · bob-cli-13b.3--2] PROPOSED FOLLOW-UP: capture warns twice on a Mac about one missing block link typed in two letter cases, and a unit test fails there because of it. native::capture::tests::unresolved_links::each_target_and_id_is_reported_once_in_draft_order failed in macOS run 51271492978 (unit job 158380249379, commit 1870c8747; 11027 passed, 1 failed) with an extra "[[Sase_Bob#^NOPE]] finds nothing". Cause, read from the code and not reproduced: in src/native/capture/unresolved_links.rs, resolve() accepts the typed path when fs::metadata finds a file, and a Mac's file system ignores case, so Sase_Bob.md and sase_bob.md become two identities; only the Missing branch lowercases its key. Both parts are unchanged at 9425a709. It came from bob-cli-134.1.2, whose epic is closed. No bead mentions the test. The Neighbors lint error currently stops the Mac unit job before its tests, so this will show again once lint is fixed, and the release train needs macos / unit to pass.

## Dependencies

- **Depends on:** [bob-cli-13b.1](bob-cli-13b.1.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-13b.2](bob-cli-13b.2.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-13b.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.3.md) | [bob-cli-13b.3](bob-cli-13b.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a826568`](https://github.com/bobs-org/bob-cli/commit/a8265681106b72d31c7b3d0983acd8c1531c330a) | feat(ci): reuse finished, running, and rebased Mac checks | [bob-cli-13b.3](bob-cli-13b.3.md) | 2026-12-23 04:56:05 EST |
| bob-mac-capture | [`bob-mac-capture@9bd9fdb`](https://github.com/bobs-org/bob-mac-capture/commit/9bd9fdb9f000e386e83206a982d57fa2543d4efa) | feat(ci): reuse finished, running, and rebased Mac checks | [bob-cli-13b.3](bob-cli-13b.3.md) | 2026-12-23 04:56:34 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.land--6][1] | See whether the clean-rebase rule has landed and how it is applied | 1 |
| read-by | [agent:bob-cli-125.1.land][2] | Map leftover issues onto this phase | 1 |
| read-by | [agent:bob-cli-12d.1.land][3] | Check whether it covers landed reruns after master moves | 1 |
| read-by | [agent:bob-cli-13b.2--1][4] | Check whether the next phase has started and already covers the whole-run rerun seen in the live check | 1 |
| read-by | [agent:bob-cli-13b.3--1][5] | Finish gate-reuse phase: need notes and design | 1 |
| read-by | [agent:bob-cli-13b.land][6] | Cross-check landing dispositions against any updated phase proposals | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-125.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.2.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.3.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-13b.land.md

<!-- sase:referenced-by:end -->
