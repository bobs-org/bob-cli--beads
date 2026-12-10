# Bead: bob-cli-wc.8.5 — Finish bob-cli-wc.8 - record-note comma rewrite, live Record Link dates and cabinet fixes, and real-reply Mac record tests

[Bead Pages](../README.md) / [bob-cli-wc.8](bob-cli-wc.8.md) / bob-cli-wc.8.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-wc.8.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.land.md) · **Assignee:** `bob-cli-wc.8.5.land`
**Created:** 2026-12-10 00:54:54 EST · **Closed:** 2026-12-10 14:25:13 EST
**Plan:** [202612/record\_links\_finish.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/record_links_finish.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_links_finish.md

<!-- sase:links:end -->

## Description

On a record note, bob's capture-rewrite answers a typed comma with the record_ref alias, so Bob Mac Capture's comma restore and record_ref tip work against real bob. Record cards show real mention dates, pick the right snippet, scroll jumps in every view mode, and are deployed to the vault. The Mac's Return, comma, and A9 behavior is proven against real bob replies rather than hand-edited fixtures.

## Notes

[2026-12-10T08:50:55Z · bob-cli-wc.8.5.land] LAND REVIEW / TRIAGE: Read this epic and every note on phases bob-cli-wc.8.5.1, .2, and .3; none contains a PROPOSED FOLLOW-UP entry. No unrelated task proposal is being deferred to the tale. The optional Obsidian live pass (.2 note 1), Mac latency/end-to-end pass (.3 notes 1-3), and best-effort scratch compile are recorded limitations explicitly allowed by the plan; the reported macOS precommit run 48501904537 was independently confirmed green through Build/Test/Bundle/Launch/Install. Actual master 2d41843e run 48507414144 was still in progress during review. Three EPIC-CAUSED gaps remain: (1) .1 note 1 and 9f3c0f2c record rewrite-record-comma p95 5.711ms -> 9.406ms (+64.7%), exceeding the governing 20% regression limit with no recorded exception; remeasure comparable release binaries and optimize if confirmed. (2) In the current compiled plugin, recordLinkIndexMentionStamp on a stamped root followed by two sibling children returns the root date for child 1 but null for child 2: recordLinkIndexFirstLevelBulletLine stops at the equal-indent preceding sibling. Fix first-level ownership for nested mention dates/snippets. (3) CaptureModifierAliasTests feeds record-complete-record-ref-empty.json (query zzzz, cursor 22) to the bare-plus draft (cursor 18) and restores after waiting only for rewrite/arm, so it proves the pre-response window, not a settled truthful empty list. Generate an empty-album bare-plus fixture and wait for current completed empty response before Space/Escape. These stay epic work, not new tasks. Integration review: bob-cli 4aeec603 book overwrite has no overlap; plugin 72e83cbe and 8e1970cd/02bf9dcf/3117155a/8c0366ac/2b335af0 add chapter cabinet lifecycle/source behavior without editing Record Link code, and the combined record-walk/Links/chrome/chapters suites pass (84 tests). No later Mac commits than 2d41843e, no unfetched master drift in the three checkouts. No epic-symbol entries. Epic remains open; a medium tale will repair these gaps and own nested closeout.

[2026-12-10T08:53:35Z · bob-cli-wc.8.5.land] LAND REVIEW ADDENDUM: npm run build:check passed on bob-plugins 2b335af0. Explicit bob plugins list --repo <opened bob-plugins checkout> --no-pull reports bob-ledger-tools and bob-navigation-hotkeys drift (10 other plugins synced); the ledger-tools deploy is stamped as a dirty build from e50bf94f, while current committed sources include later chapter work. The repair tale includes guarded integration/deployment and baseline adoption per docs/develop/deployment.md; no force overwrite is authorized. This is deployment integration work, not a separate follow-up task. A medium tale, sase_plan_record_links_final_repairs.md, covers the three epic-caused corrections and explicitly owns wc.8.5 closeout followed by readiness review of plan parents wc.8 and wc.

[2026-12-10T15:23:37Z · bob-cli-wc.8.5.land] LAND REVIEW 2 (bob-cli-wc.8.5.land rerun): The repair tale record_links_final_repairs landed the bob-cli comma-rewrite perf fix (9b0ae173/c9d70c05; final 30-run A/B rewrite-record-comma p95 6.318 ms vs 5.425 ms baseline, +16.5%, passes 20%) and the plugin nested-stamp fix (bob-plugins 60faef8d; record-walk 21/21 and cabinets-links 25/25 pass at fed423cf, build:check clean, bob-ledger-tools reports synced). Its closeout never ran: its Mac work left bob-mac-capture master CI red from 916b3f7b through b7f41204 (last green 2d41843e) on five record tests. Root cause, EPIC-CAUSED: def43782 regenerated record fixtures against a bob whose record-note [[ and (( completion was swallowed by the grammar-45 catch-all NoMenu in record_completion_at (21d00ce3, phase wc.5, unreleased; reproduced on a 91f1a2dd debug build: 'Ramen Nagi @eat/ + note [[d' -> empty, 'Buy milk [[d' -> wikilink_note). e900eb07 then deleted the record-note link tests and enshrined empty replies. The 916b3f7b settled-empty test waits for a completionResponse the model never publishes for empty replies, and it moved the populated/doubled/undo/paste/stale/tip subcases to the single-record album. TRIAGE: no PROPOSED FOLLOW-UP entries on .1/.2/.3; nothing filed. The CI noise is already tracked: the SnoozeWakeHUD countdown miss is bob-cli-vo, CaptureCore background-lane expiry is bob-cli-v4, and runner 'no steps reported' failures are bob-cli-wf. Bob's value-tie order shifting between regenerated vaults is fixture churn, not a defect (deterministic per vault), so declined. INTEGRATION: bob-cli 983b5134/91f1a2dd/7c020306 (route scopes, auto-apply, type accelerators) never auto-apply record_ref and do not overlap; 9014326a/ea2924d4 are highlights-only; plugin 37caddc6/c884fc40/68010206/46219a89/fed423cf leave record-link stamp code intact; Mac ccf7b47d/ccc1f814 add route-scope fixtures only. No epic-symbol entries for wc.8.5/wc.8/wc; bob-cli has no symvision recipe. Remaining epic work proposed as medium tale sase_plan_record_wikilinks_and_mac_green.md: fix bob record-note wikilink completion, regenerate Mac fixtures, restore the tests, green macos-ci-check, then close wc.8.5, wc.8, and wc.

[2026-12-10T17:13:51Z · bob-cli-wc.8.5.land--3] LAND BLOCKER: exact-SHA macOS CI run 48597879513 failed on snapshot 18a640808b04d0c3e150dd4a2a7f5ec3115090bd (https://github.com/bobs-org/bob-mac-capture/actions/runs/48597879513). Formatting and app Build passed; Test failed compiling its test target in Tests/BobMacCaptureTests/CaptureRecordPanelTests.swift: `testAssistChainAcceptsStatusCategoryLocationThenSubmitsOnce()` uses throwing `XCTUnwrap` at lines 647 and 661 without a throwing test signature (`errors thrown from here are not handled`). `swift test` did not run; no hang artifact was uploaded. Pending: fix that compile error and rerun Scripts/macos-ci-check until the exact SHA is green. Bob CLI docs-gen/check/docs-check and Mac portable-check/docs-check passed. Scratch Mac typecheck is staged as monitor ancszr and will be recorded separately. Keep this bead and its ancestors open; do not mark linked plans done.

[2026-12-10T17:26:48Z · bob-cli-wc.8.5.land--4] LAND BLOCKER UPDATE (bob-cli-wc.8.5.land--3): The best-effort Mac scratch check finished from a fresh rsync copy; Scripts/bundle.sh passed, but Scripts/typecheck-tests.sh exited 1 (monitor ancszr72a5ax, 422944 ms). The test-target typecheck reproduced two compiler errors in Tests/BobMacCaptureTests/CaptureRecordPanelTests.swift inside testAssistChainAcceptsStatusCategoryLocationThenSubmitsOnce(): line 647:27 and line 661:29, both “errors thrown from here are not handled” at try XCTUnwrap (statusIndex and categoryIndex). The test method does not handle those throws. BobMacCaptureInstallHelperTests, CaptureCoreTests, and RefsCoreTests passed; remaining output was warnings. This script type-checks test targets against a stub and does not run XCTest. This confirms the blocker in exact-SHA macOS CI run 48597879513, snapshot 18a640808b04d0c3e150dd4a2a7f5ec3115090bd: required Test failed; formatting and app Build passed, runtime tests did not run. Pending gate: handle both throws in the test and rerun Scripts/macos-ci-check until exact-SHA macOS CI is green. Keep bob-cli-wc.8.5 and both parent epics open; no plan status changes.

[2026-12-10T18:44:38Z · bob-cli-we.land] DISCOVERED ISSUE (bob-cli-we land agent, corroborating bob-cli-we.5 note #1 and bob-cli-we.6 note #5): bob-mac-capture master CI is still red on exact SHA 21a9d9b1 (feat(capture): apply route-scope expansions, run 48608382077, https://github.com/bobs-org/bob-mac-capture/actions/runs/48608382077). 6281 tests ran, 4 assertion failures in only two tests: CaptureRecordPanelTests.testRecordTaskPickerShowsAddBlockIDAndCancelsBackToPicker and testRecordTaskPickerYieldsToChipThenRestoresCard. Those are the remainder of this epic's five record tests red since 916b3f7b; e44099e2/42776c64 fixed the other three. Bundle, signature, Launch smoke, and Install steps are still skipped while Test is red. Every route-scope suite passed in that run (56 RouteScope test cases, 0 failed). The testAssistChainAcceptsStatusCategoryLocationThenSubmitsOnce compile break from note #4 was fixed by the one-token 'async throws' change carried in bob-mac-capture 21a9d9b1, so CI now compiles and runs the test target. Left with this epic rather than filed as a task because note #3 records these record tests as epic-caused.

[2026-12-10T19:25:13Z · bob-cli-wc.8.5.land] LANDED (bob-cli-wc.8.5.land rerun). VERIFIED: Phases .1/.2/.3 closed; every note reconciled; no PROPOSED FOLLOW-UP entries. (1) bob-cli comma rewrite 9f3c0f2c loads the record policy (record_ref alias + "on a record note" tip); perf repair 9b0ae173/c9d70c05 brings the 30-run release A/B rewrite-record-comma p95 to 6.318 ms vs 5.425 ms baseline (+16.5%, under the 20% gate); docs 77bd7a41/7f47361e. (2) bob-plugins Record Link dates/snippets/jumps/eye-off icon (.2) plus nested-stamp ownership fix 60faef8d; `bob plugins list --no-pull` at 140fe104 reports all 12 plugins synced (bob-ledger-tools bytes match committed source); only docs commits a77c000e/140fe104 since fed423cf. (3) Grammar-45 record-note wikilink regression fixed in bob-cli 46bcbf76 (RecordCompletionClaim::EditorAssist after every record-owned claim; rewrite callers pass false; complete_records test covers [[d/[[dev#/(( on create and update plus unchanged record_ref/record_tag/record_section/value/title cases; ubuntu CI test green at b6d4d437). Mac fixtures regenerated from that bob (42776c64/a6bb36a2), link tests restored and comma/A9 test repaired (e44099e2). REMAINING EPIC-CAUSED DEFECTS FIXED HERE: e44099e2's `try XCTUnwrap` in a non-throwing test broke the Mac test target (throws added by unrelated bob-cli-we.6 commit 21a9d9b1), and b7f41204's diagnostic XCTAssertNotNil(model.completionResponse) in both testRecordTaskPicker* tests was false by design (handleWikilinkTaskCompletion dismisses the inline list; master 21a9d9b1 run 48608382077 failed only those 4 assertions). Replaced with an assertion

… and 1583 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.8.5.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.land/README.md) | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 17 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`9b0ae17`](https://github.com/bobs-org/bob-cli/commit/9b0ae17395f6c82fa5b6fdcaa8e8a73d465f0a6e) | perf(capture): skip album presentation reads for rewrite policy | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:57:37 EST |
| bob-mac-capture | [`bob-mac-capture@916b3f7`](https://github.com/bobs-org/bob-mac-capture/commit/916b3f7b34403033af5f3cd96bb70ef8a9b9f832) | test(mac-capture): verify settled record alias restoration | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:58:24 EST |
| bob-plugins | [`bob-plugins@60faef8`](https://github.com/bobs-org/bob-plugins/commit/60faef8dfd37222ae8868f1d6daf97c04009c2f6) | fix(ledger-tools): resolve record links across sibling bullets | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 04:59:06 EST |
| bob-cli | [`c9d70c0`](https://github.com/bobs-org/bob-cli/commit/c9d70c0567f4f2bf40192bf18237b10a76fa56d4) | perf(capture): buffer album frontmatter reads | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:24 EST |
| bob-mac-capture | [`bob-mac-capture@def4378`](https://github.com/bobs-org/bob-mac-capture/commit/def4378293521c58e17a36ed8c0c9394fd126364) | test(mac-capture): regenerate record link fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:11:59 EST |
| bob-cli | [`77bd7a4`](https://github.com/bobs-org/bob-cli/commit/77bd7a41b81782abb9b835f99814adb4f8966282) | docs(capture): record comma rewrite gate results | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 05:43:22 EST |
| bob-cli | [`7f47361`](https://github.com/bobs-org/bob-cli/commit/7f47361e4678d1d3dcdf2f30b2db342278a81eb8) | docs(capture): scrub home path from performance report | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:15 EST |
| bob-mac-capture | [`bob-mac-capture@e900eb0`](https://github.com/bobs-org/bob-mac-capture/commit/e900eb07cdd826107acd49094dff656f3d23be99) | test(capture): align record tests with Bob 0.8.0 replies | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 06:30:51 EST |
| bob-cli | [`83c1d05`](https://github.com/bobs-org/bob-cli/commit/83c1d05ccc76ccbce5e2312663423819f65b2414) | test(refs): resync book fixture before rename | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:56:49 EST |
| bob-mac-capture | [`bob-mac-capture@ad10249`](https://github.com/bobs-org/bob-mac-capture/commit/ad10249420ecc865bfa90cf5efa87c6c586e71cf) | test(capture): align record fixtures and selection | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 07:57:28 EST |
| bob-mac-capture | [`bob-mac-capture@b7f4120`](https://github.com/bobs-org/bob-mac-capture/commit/b7f41204ccf6aec053583e37d928b7c9e16cac00) | test: report Bob calls in record capture failures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 09:32:58 EST |
| bob-cli | [`46bcbf7`](https://github.com/bobs-org/bob-cli/commit/46bcbf76c4e21b9aa52157b4006a0333516c4fee) | fix(capture): restore record note wikilinks | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:04:00 EST |
| bob-mac-capture | [`bob-mac-capture@e44099e`](https://github.com/bobs-org/bob-mac-capture/commit/e44099e29209e3fa7370315255293107b443b2b6) | fix(capture): restore record note wikilinks | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:04:37 EST |
| bob-mac-capture | [`bob-mac-capture@42776c6`](https://github.com/bobs-org/bob-mac-capture/commit/42776c6483019d4e0cbfd930384a7b4695dee31c) | test(mac-capture): regenerate record wikilink fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 11:22:08 EST |
| bob-mac-capture | [`bob-mac-capture@a6bb36a`](https://github.com/bobs-org/bob-mac-capture/commit/a6bb36a23807b57de1471129e756ccd1235eaccd) | test(capture): refresh generated record fixtures | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 12:15:54 EST |
| bob-mac-capture | [`bob-mac-capture@daf566d`](https://github.com/bobs-org/bob-mac-capture/commit/daf566df3bedb66ea618231cb7b50da58a52f1bd) | test(capture): assert the wikilink\_task reply behind record task pickers | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 14:28:01 EST |
| bob-cli--plans | [`bob-cli--plans@b44037e`](https://github.com/bobs-org/bob-cli--plans/commit/b44037e9f026fdbe1d3678d8e71f834914ba21b4) | chore(plans): mark the record links plans done after nested landing | [bob-cli-wc.8.5](bob-cli-wc.8.5.md) | 2026-12-10 14:28:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.2][1] | Need phase notes and final epic decisions for the assigned implementation | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--1][2] | Review the landing scope, phase links, and accumulated notes before closeout. | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--2][2] | Review assigned landing bead scope and remaining plan references | 1 |
| read-by | [agent:bob-cli-wc.8.5.land--3][2] | Review the assigned record wikilinks bead and its recorded verification scope | 3 |
| read-by | [agent:bob-cli-we.land][3] | Check whether the failing Mac CaptureRecordPanelTests task-picker tests are owned by this active record epic | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-wc.8.5.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
