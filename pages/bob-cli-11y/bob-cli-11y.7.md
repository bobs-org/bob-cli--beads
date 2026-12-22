# Bead: bob-cli-11y.7 — Pull-In reason (( band: Open by default, ⌘X for Closed

[Bead Pages](../README.md) / [bob-cli-11y](README.md) / bob-cli-11y.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.7` · **Size:** small
**Created:** 2026-12-21 10:35:46 EST · **Closed:** 2026-12-21 22:43:45 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

## Description

mac-pullin-scope: the Pull-In `((` band fetches `-O` by default and toggles `-C` with ⌘X per token, resetting when the caret leaves the token, with an old-bob fallback and a payload bench.

## Notes

[2026-12-21T22:07:31Z · bob-cli-11y.7] PROPOSED FOLLOW-UP: Add per-token Open/Closed scope to the Pull-In `((` reason band — its existing task fetch still uses mixed `--links-only --task-links` results and has no ⌘X scope, closed-state reset, old-bob fallback, or payload bench.

[2026-12-21T22:08:17Z · bryanbugyi34@gmail.com] NO COMMIT (incomplete): Pull-In Closed scope contract is absent; this turn recorded the precise remaining work for epic triage. (agent bob-cli-11y.7)

[2026-12-21T22:20:28Z · bob-cli-11y.7--esc_03fa1e28] Baseline verified for CS9 on apollo with bob capture-complete -L -T -f json -c 6 -- "See ((" — unflagged 3,384,445 bytes (6,766 rows), -O 318,025 bytes (681 rows, omitted_closed_tasks=6,085), -C 3,206,264 bytes (6,085 rows). Checked disjoint (note_path,line) sets and exact union, no done/ in Open. Open is 90.6% smaller, still above 300 KB as tracked by bob-cli-11y.1 note #1. SASE refused opening the Mac checkout at 18.6 GiB free vs required 20 GiB. Swift implementation, tests, docs, and macOS CI still pending.

[2026-12-21T22:46:21Z · bob-cli-11y.7--1] Implemented CS9 in the linked Mac Capture checkout on 7d2ea54a. Pull-In task results use --open-first by default and --closed-tasks for exact Command-X or click on that token. Preserves Cut, IME, NAME, stale-row guards, badges, announcements, and unflagged fallback on rejection. On the Mac, direct byte counts with the app argv (--all-tasks --links-only --task-links --cursor 6 --format json -- "See ((") were 3,385,174 mixed, 317,473 Open (-90.6%), 3,207,651 Closed. Scripts/capture-perf-report --last 1h found no live signposts and reports timing, not payload. 43 focused Swift tests passed on athena and the changed Mac Swift parsed on macOS. Full portable-check, Mac scratch bundle/typecheck and exact-SHA GitHub checks are still required before closing.

[2026-12-21T22:46:28Z · bob-cli-11y.7--1] PROPOSED FOLLOW-UP: During bob-cli-11y.8 trim the mounted bob-plugins docs/bob-navigation-hotkeys.md by at least 26 words (6026 vs 6000). It is the only lint failure left in the Mac just docs-check with both linked docs mounted. All edited Mac pages meet their limits. The plugin document is unchanged by this phase.

[2026-12-21T22:58:00Z · bob-cli-11y.7--2] Monitor wsdv8cr3k41m stopped on Athena before either Mac check. The sole failure (3,664 tests, 2 skipped) was SasePreloadTests.testEditsRefuseClosedGate, which looked for literal grammar 52 in a grammar-53 fixture and never set 51. Changed the test to assign 51 in JSON and fixed the same stale version assumption in CaptureEditorHighlightTests from upstream CI run 50910128193. No production recipe changes. Mac swiftc -frontend -parse passed all changed files. The plugin hotkeys page remains unchanged through f2efd950. Re-gating portable, Mac scratch and precommit CI independently. Other upstream SASE directive/recipe failures are under investigation in bob-cli-121.1, check upstream for fixes before landing.

[2026-12-21T23:52:09Z · bob-cli-11y.7--3] Monitor jqfmcfnvnt60 verified the carried tree on 7d2ea54a. Athena portable-check ran 3,664 tests with 2 skips and no failures. The Mac scratch ad-hoc bundle and all four test target typechecks passed. Snapshot 7456c0c9b9c1b92f36ff2f1712735bf0c6d6e5e1 matched the working tree. GitHub run 50924228897 job 157200251009 was cancelled without any steps because no hosted macOS runner acquired it (capacity annotation). Build and all other macOS steps remain unverified. Master run 50917490722 confirms the independent SASE test failures, with bob-cli-121.1 actively repairing fixtures. Plugin hotkeys page unchanged through f2efd950. Added a further CS9 regression and fix after reproducing that the CLI splice for “Superseded by ((api do” ends at 19 with caret 17, but at 22 with caret 22. A first reply inside the first word now retains Closed into the next word and still resets across a closer. Nine isolated Swift checks and 81 offline just check-scripts tests passed. Re-run full gates on the updated tree before landing.

[2026-12-22T01:13:01Z · bob-cli-11y.7--4] PROPOSED FOLLOW-UP: In bob-cli-11y.8 bring the mounted bob-plugins reference pages within 6,000 words. With bob-plugins ab73836a, just docs-check in Mac Capture now reports bob-ledger-tools.md at 6,029 as well as bob-navigation-hotkeys.md at 6,026. Only the version changed in hotkeys since f2efd950. No Mac page failed lint.

[2026-12-22T01:13:50Z · bob-cli-11y.7--4] Monitor dw8zss3c25rs ran the revised multiword opener test successfully. Athena portable-check ran 3,665 tests, two skipped, no failures. Mac scratch bundle and all four typechecks passed. Its CI=0 was spurious because python3 -u - -c consumed empty stdin and never invoked Scripts/macos-ci-check. No snapshot or Build verdict. Fetched and fast-forwarded to 9700d631ebc3c053110f163ee1f439140a69e5c3 (master run 50937878641 passed Build and Test). Kept upstream fixes to CaptureEditorHighlightTests and SasePreloadTests, verified the remaining 14-file Pull-In patch id 178876c44fdd43c115be87a4efed3d6aa9476c3b is unchanged, and checked epic-symbols (none). Full combined gate required before landing.

[2026-12-22T01:58:18Z · bob-cli-11y.7--5] Combined gate jdckj5mwpmbj passed on 9700d631ebc3c053110f163ee1f439140a69e5c3. Athena portable-check ran 3,665 tests with two skips and no failures, including testFirstReplyInsideAWordDoesNotLimitScopeToThatWord. Mac scratch ad-hoc bundle and all four test-target typechecks passed. Verified precommit snapshot 292506c308dee70856c1bfc927533b6b75ab9ca0 (tree a11b7debe1d6e4212511cfd75568738f36e0ae21) matches all 14 working changes. GitHub run 50943256428 passed Swift lint, Build, Test, Bundle, plist and signature, smoke launch and install/reinstall. Mac master still matches base. Plugin master 58aabc22 leaves both previously reported over-budget pages unchanged. Exact master push CI still required before closing.

[2026-12-22T03:06:20Z · bob-cli-11y.7--6] PROPOSED FOLLOW-UP: Investigate intermittent SaseLspStoreTests.testFenceReindentsAMultilineInsertWithTheStructuralPrefix menu timeout. Exact master push afc004b1a9ee7aacface52b496518b5bbbc3a25b on base 9700d631 matches snapshot 292506c3 (tree a11b7debe1d6e4212511cfd75568738f36e0ae21, patch 178876c44fdd43c115be87a4efed3d6aa9476c3b). In https://github.com/bobs-org/bob-mac-capture/actions/runs/50949703964/attempts/1 Build and both Pull-In suites passed. XCTest finished 6,862 tests with 2 skips and one failure waiting six seconds for three SASE menu rows after the CRLF fixture document opened. The same test took 0.288s on the identical precommit tree in run 50943256428. Consider capturing menu labels, peer state and fake server trace on timeout. No changes to the SASE path in this phase. Exact master attempt 2 job 157319667142 queued, still required before close. Plugin master unchanged at 58aabc22.

[2026-12-22T03:43:45Z · bob-cli-11y.7--7] Verified CS9 on bob-mac-capture master push afc004b1a9ee7aacface52b496518b5bbbc3a25b. Its 14-file change has the same tree a11b7debe1d6e4212511cfd75568738f36e0ae21 as precommit snapshot 292506c308dee70856c1bfc927533b6b75ab9ca0 (run 50943256428). Combined gate jdckj5mwpmbj passed Athena portable-check, the scratch Mac bundle and all four typechecks. Monitor fpvk3k0s7tp7 and gh run view confirmed CI attempt 2 at https://github.com/bobs-org/bob-mac-capture/actions/runs/50949703964/attempts/2 (macOS 26 SwiftPM job 157319667142). Checkout, script checks, toolchain, Swift lint, Build, Test, render fixture upload, Bundle, plist and signature verification, launch smoke test, install and reinstall all passed. XCTest ran 6,862 tests with 2 skips and 0 failures. All 29 CapturePullInLinkTests and 42 PullInLinkStateTests passed, including the multiword opener. The CRLF fence test from attempt 1 passed in 0.208 s with no Swift changes. Direct Mac app-argument payloads from note 4 were 3,385,174 bytes mixed, 317,473 Open (90.6% smaller) and 3,207,651 Closed. Plugin master remains at 58aabc22, so both mounted page budget issues are unchanged and remain proposed for bob-cli-11y.8. No epic symbols.

## Dependencies

- **Depends on:** [bob-cli-11y.6](bob-cli-11y.6.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-11y.8](bob-cli-11y.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.7.md) | [bob-cli-11y.7](bob-cli-11y.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@afc004b`](https://github.com/bobs-org/bob-mac-capture/commit/afc004b1a9ee7aacface52b496518b5bbbc3a25b) | feat(capture): scope Pull-In task links per token | [bob-cli-11y.7](bob-cli-11y.7.md) | 2026-12-21 20:59:39 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.7--5][1] | Recover exact phase scope, tests and known docs issues before committing the verified tree | 1 |
| read-by | [agent:bob-cli-11y.8][2] | Sibling phase outcomes for the docs sweep | 1 |
| read-by | [agent:bob-cli-11y.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md

<!-- sase:referenced-by:end -->
