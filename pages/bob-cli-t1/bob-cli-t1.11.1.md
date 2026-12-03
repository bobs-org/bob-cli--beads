# Bead: bob-cli-t1.11.1 — Narrow CapturePanelModel's keystroke work

[Bead Pages](../README.md) / [bob-cli-t1.11](bob-cli-t1.11.md) / bob-cli-t1.11.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.land`
**Created:** 2026-12-02 14:06:07 EST · **Closed:** 2026-12-03 02:12:47 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_main_actor.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md

<!-- sase:links:end -->

## Description

CapturePanelModel updates only the views that consume each keystroke result, keeps exact cached draft text, and prepares completion and picker presentations away from the main actor without changing capture behavior.

## Notes

[2026-12-02T22:49:20Z · hd] MASTER BUILD FIX: bob-mac-capture cde14982 (fix(capture): rename the preview presentation owner so CapturePanelModel compiles) restores the macOS Build that 3cdae5a7 (t1.11.1.2) broke and 2ddcd36d/45bbf532 (t1.11.1.3/.4) kept broken. Exact-SHA run 46987643301: Lint and Build succeeded; the Test list will follow in a later note. Fixes beyond the rename: (1) CapturePanelModel.preview -> previewPresentation (func preview() is unchanged); (2) presentPicker's index autoclosure is now @escaping; (3) taskCatalogIndex/dependencyPickerIndex are now nonisolated; (4) CapturePickerNeedRules.resolve's local needs(_:) shadowed its parameter, so it is renamed has(_:); (5) BlockIDPickerIndex.count was added; (6) the test targets did not compile (PreviewPane(model:) missing preview:, CaptureCompletionCandidate argument order, identityTokenProvider needed @testable import CaptureCore). Neither t1.11.1.2 nor .3 ever compiled on macOS, so the land agent must verify those phases against cde14982 or later.

[2026-12-02T23:33:08Z · hd--1] TEST LIST for bob-mac-capture master cde14982 (preview-owner compile fix). Exact-SHA run 46987643301: Lint ok, Build ok, Test FAILED by a hang. The 20-minute watchdog killed xctest inside CaptureCoreTests.BobProcessClientTests.testCancelledTaskBeforeStartDoesNotBlockTheLane after 318 cases, with no assertion failures before it, and Bundle/smoke/install were skipped. That hang is a t1.9 lane flake, recorded on bob-cli-t1, not a t1.11.1 regression. Same-tree run 46992253716 (hc's macos-ci-check snapshot fd747384, tree identical to cde14982): Lint ok, Build ok, Test FAILED with 54 failures and 5727 passes, no hang; the lane test passed in 0.062s. Known t1.10 leftovers: 6 of 7 still fail; CaptureRelationPanelTests.testRelationCardRenamePreviewKeepsLatest passed this run. NEW: 48 failures that all passed at the last full-Test baseline 6e50efe1 (run 46959246294). 666ebee8 (run cancelled), 3cdae5a7, 2ddcd36d, and 45bbf532 never reached Test, so these only surfaced now. None come from cde14982: no failing suite is in a test file it edited, its needs-to-has helper rename preserves behavior, and its escaping/nonisolated/count edits only make 45bbf532's async design compile. 47 are picker tests, attributed to t1.11.1.4 / 45bbf532: presentPicker now builds the presentation in Task { await presentationWorker.preparePicker(...) }, so assertions made right after a picker opens, or after Command-X, Escape, or accept, see nil picker state, 'Loading ...' footers, or the open prompt. By suite: CapturePanelModelTests 20, CaptureTaskGotoPanelTests 5, CaptureNoteGotoPanelTests 4, CaptureNoteGotoRecentPanelTests 4, CaptureParentTaskPanelTests 3, CaptureRelationPanelTests 3, CaptureAliasTipPanelTests 2, CaptureNoteGotoArchivePanelTests 2, CaptureCaretGotoBrowsePanelTests 1, CaptureRecordPanelTests 1, CaptureTaskCompletePanelTests 1, CaptureTaskLinkPanelTests 1. 1 is non-picker: CaptureRelatedLaneTests.testRapidEditsAreDebouncedAndTheSettingSuppressesTheLane (expected 1 related fetch, got 2), which first fails somewhere in 666ebee8..45bbf532 (t1.11.1.1-.4); not bisected. Master Test stays red until these 48 are fixed; the land agent must not treat them as pre-existing. Full names: 🔒 cde14982-test-failures.txt

[2026-12-03T04:08:38Z · bob-cli-t1.11.1.land] FOLLOW-UP TRIAGE (all seven PROPOSED FOLLOW-UP entries reviewed using sase_new_task, searches across all statuses, recent-task sweep, and active-epic causal review):
1. .1 note #1 note_goto search smoke: corroborated on active bob-cli-sz, which owns 3136a4c4. Current ad296c2b source section still omits note_goto while the smoke case expects it. Existing generated search.json is stale (still // syntax) and cannot validate current source. No duplicate task.
2. .1 note #4 seven baseline hosted failures: current exact-SHA Mac push CI 47026568175 and identical-tree snapshot CI 47026931765 pass. However .4 changed four pending-preview action-title expectations from Close/Start to Capture, contradicting documented disabled labels. Retain restoration in this epic repair tale and record it on containing epic bob-cli-t1; no unrelated task for masked behavior. Other named failures are green; no new task based only on obsolete runs. The cancellation hang already belongs to t1.9/t1 and is not newly claimed solved.
3. .2 note #1 docs budgets: current ad296c2b word counts are configuration 6044, vault-format 6091, JSON outputs 6117 against 6000. Added independent +1 to bob-cli-s2 and DISCOVERED ISSUE to causally related active bob-cli-t2 / seal phase t2.13. No duplicates. Mac capture-previews is now 6000 after d9f1a04a: decline resolved overage. develop/plugins/validation is a warning-level 8000 cap, not a failing gate: decline proposal as a CI bug.
4. .3 note #2 preview redeclaration: resolved by cde14982 plus fc7a993a and verified by the current full macOS CI. This was epic work, not a separate task.
5. .3 note #3 docs budgets: consolidated into outcome 3, including vault-format.
6. .4 note #4 content caps: consolidated into outcome 3.
7. .4 note #5 duplicate native vault_cache module: decline as resolved by b8cdc3c9 (removes orphan mod.rs) and 3853ce41 (explicit native/vault_cache.rs path), both present in ad296c2b; no duplicate task. No just check-full was run.
No newly created task beads. Keep these outcomes in the eventual epic close note.

[2026-12-03T04:09:40Z · bob-cli-t1.11.1.land] LAND VERIFICATION AND REMAINING WORK: Read all four children and every note; reviewed plan:202612/capture_main_actor.md, enclosing mac-hold/mac-main-actor requirements and all nine cited decisions. Audited Mac epic commits 666ebee8, 3cdae5a7, 2ddcd36d, 45bbf532, fc7a993a, 3c0d0c59, 63b25ee7, 618561eb, 2b1bc7ac, 1a9631e2 and bob-cli e85a7268/612f1f4f/88a66f5a/781e8266 with current source. Current Mac HEAD 1a9631e2 is clean and has green exact-SHA push CI 47026568175; snapshot baa7950b is tree-identical (6c30f6fa627a9963b27899896d11e900437e30e0), CI 47026931765 Lint/Build/Test/Bundle/signature/smoke/install all success. No new remote commits appeared on fetch. Editor text cache, three child owners, preview freshness, bounded detached worker and source indexes are present; old compile errors fixed. Green tests do not cover all approved invariants.
Remaining epic work for a medium tale: (A) presentPicker and >80-candidate updatePickerFilter clear pickerPresentation while awaiting work; preserve last-good rows with delayed dim cue and current-filter accept guards; adapt test waiters to wait for current publication, not merely nonnil held data. (B) applyNonActiveTaskCompletion and placeMenuPresentation/taskTypeMenuPresentation still shape candidates/menu groups synchronously on the main actor; move pure response shaping to the bounded worker and cache finished values, with complete deduplicated shell layout inputs. (C) .4 masked t1.10 pending preview labels by changing Close/Start expectations to Capture; restore documented disabled labels without granting submit authority. (D) integrate concurrent Mac 6671b3aa Gap Notes: every GapNoteSession.setDraft update currently forwards objectWillChange to CapturePanelModel, so scope its observation locally and project shell lifecycle only.
Drift review: concurrent 44a4daa3 day-ribbon markers remain in their dedicated view/core; d9f1a04a trims docs; cde14982 compilation repairs are incorporated. The immediately preceding 4fedae8c clip UI and 6e50efe1 held-card layout remain intact. bob-cli Gap Notes/clip/root/cache commits since e85a7268 add no replacement state owner; they remain Bob-authored semantics, and Gap Note UI is the integration gap above. No Rust behavior change is needed for this repair. No --epic-symbol entries currently exist for this epic or parent phase bob-cli-t1.11. Live Mac timing proof remains explicitly owed to bob-cli-t1.14. Epic and parent phase remain in_progress, plan remains wip; a tale coder must finish both closes in its final code turn before its own commit/push, leaving bob-cli-t1 to its waiting land agent. Follow-up outcomes are in the preceding triage note.

[2026-12-03T07:12:47Z · bob-cli-t1.11.1.land--5] Verified remaining work A–D plus docs after green macos-ci-check. Children .1–.4 already closed; epic-symbols empty. Parent is phase bob-cli-t1.11.

Held picker last-good rows, delayed dim cue, current-filter accept guards, first-open intent, waiter latest-wins. Off-main inline completion preparation, cached menus, shell layout projections. Gap Note owner so draft/recall does not parent-broadcast. Restored pending Close/Start labels with submit still refused.

Guards: picker-hold, gap-note, pending-preview-labels; signpost completion-prepare.

Commits: bob-mac-capture 42768724 feat(capture): hold picker rows and finish presentation isolation; bob-cli cf4425fb docs(capture): register picker-hold, gap-note, and pending-preview guards; bob-mac-capture 96de9cbc test(capture): await picker-hold values before XCTest asserts; bob-mac-capture 41cd0372 fix(capture): authorize preview picker filters before accept; bob-mac-capture 6834c339 fix(capture): keep flipped picker rows and drop stale rename previews; bob-mac-capture 84d1410c test(capture): assert picker-hold cue before the worker barrier.

portable-check 3040 tests, 1 skipped (cannot type-check BobMacCapture targets). macos-ci-check snapshot SHA 231221f80d832ee82a538ad88c9d5cc1a830b222 tree 84d95416d419807ecea96eb941d53b15dac18d78 (same tree as 84d1410c); run https://github.com/bobs-org/bob-mac-capture/actions/runs/47052034309. Lint Swift formatting ok, Build ok, Test ok, Bundle ok, Verify plist and signature ok, Launch smoke test ok, Install and reinstall ok. Live Mac timings left to bob-cli-t1.14.

Follow-up triage (seven lander outcomes; this tale created no new task beads):
1. note_goto search smoke corroborated on bob-cli-sz; Go To phase .sz.1 owns source change.
2. seven baseline macOS failures: current exact-SHA CI passed before this tale; Close/St

… and 1885 more characters

## Attachments

- 🔒 cde14982-test-failures.txt · text/plain · 4.34082 KiB (private attachment)

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md) | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 7 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cf4425f`](https://github.com/bobs-org/bob-cli/commit/cf4425fb106d696d1f26e2590de203e014845306) | docs(capture): register picker-hold, gap-note, and pending-preview guards | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-02 23:48:45 EST |
| bob-mac-capture | [`bob-mac-capture@4276872`](https://github.com/bobs-org/bob-mac-capture/commit/4276872498b1a19d6c4db9cb0407eda167f08112) | feat(capture): hold picker rows and finish presentation isolation | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-02 23:49:31 EST |
| bob-mac-capture | [`bob-mac-capture@96de9cb`](https://github.com/bobs-org/bob-mac-capture/commit/96de9cbcf9c61347dd526eb25c72cb9f01765a75) | test(capture): await picker-hold values before XCTest asserts | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 00:03:08 EST |
| bob-mac-capture | [`bob-mac-capture@41cd037`](https://github.com/bobs-org/bob-mac-capture/commit/41cd0372afcf661033adecf6bf1b155b1593652d) | fix(capture): authorize preview picker filters before accept | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 00:37:02 EST |
| bob-mac-capture | [`bob-mac-capture@6834c33`](https://github.com/bobs-org/bob-mac-capture/commit/6834c339901e32b82a53af521449205209f1aa19) | fix(capture): keep flipped picker rows and drop stale rename previews | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 01:13:05 EST |
| bob-mac-capture | [`bob-mac-capture@84d1410`](https://github.com/bobs-org/bob-mac-capture/commit/84d1410c0ae24899c90429c66609f65d20ef4fd6) | test(capture): assert picker-hold cue before the worker barrier | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 01:41:18 EST |
| bob-cli--plans | [`bob-cli--plans@8a8d8e1`](https://github.com/bobs-org/bob-cli--plans/commit/8a8d8e1a5b0787c343263ec394edca87c936bf77) | chore(plans): mark capture\_main\_actor done | [bob-cli-t1.11.1](bob-cli-t1.11.1.md) | 2026-12-03 02:14:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need parent epic scope and notes | 2 |
| read-by | [agent:bob-cli-t1.11.1.4--7][2] | Review parent epic scope and required phase closure semantics | 1 |
| read-by | [agent:bob-cli-t1.11.1.land--5][3] | Need the parent link after child epic close | 2 |
| read-by | [agent:bob-cli-t2.11][4] | Check whether the epic that broke bob-mac-capture master Build is tracking the preview() redeclaration | 1 |
| read-by | [agent:hd][5] | Check status before adding notes citing the mac compile fix cde14982 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.4.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.11.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.hd.md

<!-- sase:referenced-by:end -->
