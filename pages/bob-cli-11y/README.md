# Bead: bob-cli-11y — Open by default, Closed on ⌘X: one scope contract for every Bob task picker

[Bead Pages](../README.md) / bob-cli-11y

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9y.plan.md) · **Assignee:** `bob-cli-11y.land`
**Created:** 2026-12-21 10:35:44 EST · **Closed:** 2026-12-23 01:59:37 EST
**Plan:** [202612/task\_picker\_closed\_scope.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_picker_closed_scope.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_picker_closed_scope.md

<!-- sase:links:end -->

## Description

Every closed-capable Bob task picker in Obsidian and Mac Capture opens on open tasks only and switches to newest-first closed history (Done, Cancelled, done/) with one ⌘X / Mod+X. Pickers never merge history in silently, every surface uses the same copy and visual cue, and the verified `~~` / relation scope bugs are fixed.

## Notes

[2026-12-21T19:10:40Z · bob-cli-11z--esc_2288998b] DISCOVERED ISSUE: bob-mac-capture master is red on macOS CI from bob-cli-11y.5 (febc9e01), which landed with no macOS run: its master run 50854983616 was cancelled before any step (no runner). The next master run, 50862267154 on a4b7b2e0 (febc9e01 + bob-cli-11z's hotkey change), fails Test with 5 failures in 3 tests: CapturePickerDesignTests.testKeyHintsDocumentPickerKeyboardContract (:402, hints now include ⌘X where the test expects [↑↓ ↩ ⌃↩ ~ ⌘↩ esc]); CaptureWikilinkTaskPanelTests.testAnOpenFilterMissSendsNoClosedTasksRequest (:804/:808, statusText 'No matches' vs 'No open tasks match “footprint”'); CaptureWikilinkTaskPanelTests.testClosedFilterMissOffersShowOpen (:861/:865, 'No matches' vs 'No closed tasks match “zzz-no-such-task”'). Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall were skipped. Attribution: the same bob-cli-11z diff on e706c641 (pre-febc9e01) is fully green in run https://github.com/bobs-org/bob-mac-capture/actions/runs/50869309454. A bob-cli-11y.6 gate snapshot (ci/precommit/ce1fda36…, based on febc9e01) is already editing both test files; whoever lands next must watch master to green. Failing run: https://github.com/bobs-org/bob-mac-capture/actions/runs/50862267154

[2026-12-21T21:48:43Z · dev-1d.1.land] DISCOVERED ISSUE: dev-1d.1.1 #1, dev-1d.1.2 #1 and dev-1d.1.3 #1 reproduced by dev-1d.1.land. bob-plugins 36acd181 (bob-cli-11y.3) took docs/bob-navigation-hotkeys.md from 5996 to 6026 words by bob_docs.markdown.count_words. Mounted lint at 0afb53a1 + bob-cli 08889b4e fails that 6000 reference cap. Please bring it under cap in the scope docs pass. Broader headroom is tracked by bob-cli-rs.

[2026-12-21T21:49:30Z · dev-1d.1.land] DISCOVERED ISSUE: dev-1d.1.1 #2 and dev-1d.1.3 #2 reported a blocked deployed-vault smoke precheck. On athena with bob-plugins 0afb53a1, bob plugins list --no-pull shows exactly two drifts. Per-plugin sync --dry-run shows only main.js: block-id-prompt +481/-167 including taskPickerCloseFields, matching the 6ff32a90^..HEAD delta (11y.2/.3), and bob-navigation-hotkeys +150/-4 starting with proseTaskScopeKeyLabel, matching f146a96b (11y.4). Please reconcile these picker bundles on rollout and recheck deployed smoke. Verified the ledger plugin itself has all three files unchanged. Did not deploy other plugins.

[2026-12-22T04:18:32Z · bob-cli-121.land] DISCOVERED ISSUE: Additional repro for #2 from bob-cli-121.1 #1, .1 #4 and .2 #4. bob-cli 59e2e9850 just docs-check on bob-plugins 58aabc22 still fails at 6026/6000 on bob-navigation-hotkeys.md. Confirmed 5996 at e24aa2d0 and 6026 at 36acd181 (11y.3). Preserve the scope guidance while restoring headroom. Corroborated bob-cli-rs.

[2026-12-22T04:21:48Z · bob-cli-12a--code] DISCOVERED ISSUE: just docs-check fails its published-URLs gate on master 59e2e985: docs/develop/decisions.md:7054 mentions docs/block-id-prompt.md -> /block-id-prompt/, 'no built page'. The text comes from sase/memory/decisions/task-pickers-toggle-closed-with-cmd-x.md:57 (77ebab70, bob-cli-11y.2). The published page is /reference/plugins/block-id-prompt/. Not a flake: the mention resolves to a page the build never makes. Found while finishing bob-cli-12a, which may not edit that note. The other docs-check stages pass past it, apart from the word-budget lint in notes #2 and #4.

[2026-12-22T04:28:33Z · dev-1e.1.land] DISCOVERED ISSUE: dev-1e.1.1 #1 corroborates notes #2 and #4. bob-cli 7195231d count_words/check_budget on bob-plugins 58aabc22 still shows docs/bob-navigation-hotkeys.md at 6026/6000, blocking the Mac Capture docs gate. I confirmed 5996 at e24aa2d0 and 6026 at bob-cli-11y.3 commit 36acd181. Please retain the picker instructions while bringing the page under cap in the docs pass. plugin-apis.md is a separate pre-existing warning. Also corroborated dev-b.

[2026-12-22T06:25:23Z · bob-cli-11y.land] Landing audit (bob-cli-11y.land): not closed yet; four small gaps go to the tale sase_plan_task_picker_scope_closeout.
VERIFIED: all 8 phases against code, commits, and DECISIONS. No epic-symbol entries and no parent bead. 11y.7's NO COMMIT (incomplete) was finished by its later turns (bob-mac-capture afc004b1, green). Epic note #1 is fixed (7d2ea54a, later master runs green). Notes #2, #4, #6: hotkeys page is 5,984/6,000. Note #5: published-URL gate passes. 11y.8's unwatched docs push ddd17efb is green (run 50973989495).
INTEGRATED: bob-cli capture-complete -D (bob-cli-11x.5) put open draft tasks at the top of the Closed list for &, ~, ~~. With -C they are now left out; a typed ^ still lists them. bob-mac-capture 5fbaf5fe already withholds -D in Closed. Gates: cargo fmt, clippy, full cargo test (10,725 lib tests plus CLI suites) and just docs-check passed; after merging f79ac433e, the 366 capture_complete tests passed again.
REMAINING (tale): Linked from Closed miss copy (11y.8 #1); (( modal pill and footer hint are not clickable, and its announcement ignores the filter (found in this audit); Mac 'Completed history' wording (11y.8 #2).
FOLLOW-UPS: 11y.1 #1 payload budget -> new bob-cli-12i. 11y.7 #11 SASE menu flake -> new bob-cli-12h. 11y.3 #1 and 11y.4 #1 page budgets -> +1 bob-cli-zb and bob-cli-rs. 11y.5 #2 and 11y.6 #1 live Mac timing -> +1 bob-cli-tq. 11y.6 #3 cancelled runners -> +1 bob-cli-wf; the retry landed in bob-cli-125.1.2.
DECLINED: 11y.5 #1 (Mac CI has since run green on later trees), 11y.7 #1 (done in afc004b1), 11y.7 #5 and #8 (done in 11y.8). Note #3 and 11y.8 #3 deploy drift: no bead. The tale syncs apollo; athena still shows drift for 7 plugins, mostly from other agents' uncommitted builds, and was not touched.

[2026-12-23T06:59:37Z · bob-cli-11y.land--7] Landed and verified; closing. All 8 phases were checked against code, commits, and DECISIONS (note #7), and the four gaps found there are closed by plan:202612/task_picker_scope_closeout.md.

LANDED
- bob-mac-capture f271eb54: Mac picker history says Closed, and undated history sits in one untitled Closed section. a830ce43 had already given ((, ~ and ~~ that one section, so this work became the shared section id "closed", Bob's order, and the wording. An accessibility test that banned the word "Closed" from an undated row's label now checks that no date is spoken before the "Closed history" summary.
- bob-plugins ad1e61d7: Linked from Closed miss copy, clickable (( modal pill and footer hint, and an announcement that respects the filter.
- bob-cli: draft rows are kept out of Closed (-C); no source change was left for the closeout.

MACOS CI
- Landed commit f271eb54 (tree 8903738c), macos-ci-check --landed: every required job passed. https://github.com/bobs-org/bob-mac-capture/actions/runs/51258213528
- Precommit run on base ce274e64 (tree 56551d12), fully green: https://github.com/bobs-org/bob-mac-capture/actions/runs/51210992773
- It landed after a conflict-free rebase onto 7ea8cb49 under clean_rebase = yes (plan:202612/mac_ci_wait_loops.md), and this epic stayed open until the landed run passed.

OTHER GATES
- bob-mac-capture tree 8903738c on athena: swift format lint, build, and test pass (3,825 tests, 2 skipped, 0 failures). An earlier full run on 562830e3 plus this diff failed only the bob-cli-qk flake. Scratch bundle.sh and typecheck-tests on the Mac, just docs-check, and just check-scripts pass.
- bob-plugins (4ffa0c52 plus the diff, bob-cli 684995b78): validate, docs:check, and build:check pass. test:unit: 13,553 tests, 13,544 pass, 1 fail, 8 skipped. The failure is the bob-sase bundle ceiling (92,976 > 81,958); it also fails without the diff and is noted on bob-cli-122.9.
- bob-plugins test:perf on athena: 56 tests, 54 pass, 2 fail. The dependency and freshness benchmark failed only because the scratch copy had no .git, and passes in the real checkout. The task-structure one (anatomyRoles.has("link")) also fails on 4ffa0c52 without the diff.
- bob-cli d2e9ebaa0: 380 capture_complete tests and 17 draft_links CLI tests pass.

DEPLOY: on apollo all 14 plugins matched the bob-plugins checkout at 07:40 EST on 2026-12-22. athena's vault was not synced.
FOLLOW-UPS: triaged in note #7.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-11y.1](bob-cli-11y.1.md) | bob-cli relation closed scope, vectors, and contract docs | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.2](bob-cli-11y.2.md) | Shared JS scope helpers, the (( modal, and api.taskLinks v2 | ✓ closed | medium | 2026-12-21 | 1 | 2 |
| [bob-cli-11y.3](bob-cli-11y.3.md) | Task Card Links to / Linked from scope | ✓ closed | medium | 2026-12-21 | 1 | 2 |
| [bob-cli-11y.4](bob-cli-11y.4.md) | (( LINK band scope for every proseField host | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.5](bob-cli-11y.5.md) | Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.6](bob-cli-11y.6.md) | Unified copy, Closed capsule, and the session snapshot cache | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.7](bob-cli-11y.7.md) | Pull-In reason (( band: Open by default, ⌘X for Closed | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-11y.8](bob-cli-11y.8.md) | Cross-surface copy and docs reconciliation | ✓ closed | small | 2026-12-21 | 1 | 3 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11y: Open by default, Closed on ⌘X: one scope contract for every Bob task picker [closed]"]
    n1["bob-cli-11y.1: bob-cli relation closed scope, vectors, and contract docs [closed]"]
    n2["bob-cli-11y.2: Shared JS scope helpers, the (( modal, and api.taskLinks v2 [closed]"]
    n3["bob-cli-11y.3: Task Card Links to / Linked from scope [closed]"]
    n4["bob-cli-11y.4: (( LINK band scope for every proseField host [closed]"]
    n5["bob-cli-11y.5: Strict ⌘X for ((, ~, ~~; silent merge deleted; scope bugs fixed [closed]"]
    n6["bob-cli-11y.6: Unified copy, Closed capsule, and the session snapshot cache [closed]"]
    n7["bob-cli-11y.7: Pull-In reason (( band: Open by default, ⌘X for Closed [closed]"]
    n8["bob-cli-11y.8: Cross-surface copy and docs reconciliation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n8
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-11y.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.1/README.md) | [bob-cli-11y.1](bob-cli-11y.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.2/README.md) | [bob-cli-11y.2](bob-cli-11y.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-11y.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.3/README.md) | [bob-cli-11y.3](bob-cli-11y.3.md) | 2 |
| [bbugyi200.apollo.bob-cli-11y.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.4/README.md) | [bob-cli-11y.4](bob-cli-11y.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.5/README.md) | [bob-cli-11y.5](bob-cli-11y.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md) | [bob-cli-11y.6](bob-cli-11y.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.7.md) | [bob-cli-11y.7](bob-cli-11y.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-11y.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md) | [bob-cli-11y.8](bob-cli-11y.8.md) | 3 |
| [bbugyi200.apollo.bob-cli-11y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md) | [bob-cli-11y](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c06fb5b`](https://github.com/bobs-org/bob-cli/commit/c06fb5b2e7037703bce80f2e7e9340f0dcb83007) | feat(capture): order ~ / ~~ -C newest close first with closed fields | [bob-cli-11y.1](bob-cli-11y.1.md) | 2026-12-21 11:26:36 EST |
| bob-mac-capture | [`bob-mac-capture@febc9e0`](https://github.com/bobs-org/bob-mac-capture/commit/febc9e01be09696ede3a5bb2ef0a5cd89b14b978) | feat(capture): share strict Cmd+X scope contract across ~ and ~~ pickers | [bob-cli-11y.5](bob-cli-11y.5.md) | 2026-12-21 12:11:59 EST |
| bob-cli | [`77ebab7`](https://github.com/bobs-org/bob-cli/commit/77ebab70cf10c1b7f29c26e57c6ced8ce73ee96e) | docs(decisions): record closed task picker scope | [bob-cli-11y.2](bob-cli-11y.2.md) | 2026-12-21 12:13:44 EST |
| bob-plugins | [`bob-plugins@6ff32a9`](https://github.com/bobs-org/bob-plugins/commit/6ff32a9010edbd898973b7cc3c998f91ba7cc4fd) | feat(task-picker)!: add closed scope and taskLinks API v2 | [bob-cli-11y.2](bob-cli-11y.2.md) | 2026-12-21 12:14:20 EST |
| bob-cli | [`10e312a`](https://github.com/bobs-org/bob-cli/commit/10e312a5a9b5a81de1d9b3b01b69eb61ed6d6f49) | docs: document Open and Closed relation picker scope | [bob-cli-11y.3](bob-cli-11y.3.md) | 2026-12-21 13:05:28 EST |
| bob-plugins | [`bob-plugins@36acd18`](https://github.com/bobs-org/bob-plugins/commit/36acd181e31a218b3dadb72b1f0d1240ab2b9cff) | feat(navigation): add Open and Closed relation picker scope | [bob-cli-11y.3](bob-cli-11y.3.md) | 2026-12-21 13:06:04 EST |
| bob-plugins | [`bob-plugins@f146a96`](https://github.com/bobs-org/bob-plugins/commit/f146a96bcc95d00dcc3736610d1fd66dcd1b9ff1) | feat(prose-tasks): add per-token Open/Closed scope to (( LINK band | [bob-cli-11y.4](bob-cli-11y.4.md) | 2026-12-21 13:29:17 EST |
| bob-mac-capture | [`bob-mac-capture@a830ce4`](https://github.com/bobs-org/bob-mac-capture/commit/a830ce43a1b5d5e62e4b67fc8cfb5534c72cf4d8) | feat(capture): present Closed/Open picker chrome with a session snapshot cache | [bob-cli-11y.6](bob-cli-11y.6.md) | 2026-12-21 14:54:48 EST |
| bob-mac-capture | [`bob-mac-capture@afc004b`](https://github.com/bobs-org/bob-mac-capture/commit/afc004b1a9ee7aacface52b496518b5bbbc3a25b) | feat(capture): scope Pull-In task links per token | [bob-cli-11y.7](bob-cli-11y.7.md) | 2026-12-21 20:59:39 EST |
| bob-cli | [`9edcd7e`](https://github.com/bobs-org/bob-cli/commit/9edcd7e5e5bd79e7d06f8970afc630461db4ce65) | docs(capture): reconcile the task picker scope contract | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:39:11 EST |
| bob-mac-capture | [`bob-mac-capture@ddd17ef`](https://github.com/bobs-org/bob-mac-capture/commit/ddd17efbf0d6f3ccd7e610b008cdeb41d1bcfbab) | docs(pickers): match the shipped Open and Closed task scope | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:39:55 EST |
| bob-plugins | [`bob-plugins@5b6fb99`](https://github.com/bobs-org/bob-plugins/commit/5b6fb996d7e6745b23820d9690f4b3679d13de74) | docs(task-picker): reconcile scope docs and restore page budgets | [bob-cli-11y.8](bob-cli-11y.8.md) | 2026-12-21 23:40:34 EST |
| bob-cli | [`71bbc36`](https://github.com/bobs-org/bob-cli/commit/71bbc36b27a6feebc6663f7d2c423fce9b6b80c8) | fix(capture-complete): keep draft tasks out of Closed task lists | [bob-cli-11y](README.md) | 2026-12-22 01:26:21 EST |
| bob-plugins | [`bob-plugins@ad1e61d`](https://github.com/bobs-org/bob-plugins/commit/ad1e61d73aa181ce7d454413aa997c50c5087565) | fix(task-picker): make the (( scope chrome clickable and name read-only archives on a Linked from miss | [bob-cli-11y](README.md) | 2026-12-22 09:43:34 EST |
| bob-mac-capture | [`bob-mac-capture@f271eb5`](https://github.com/bobs-org/bob-mac-capture/commit/f271eb54e4bd677b05ec58ccd09f3f58d0dd99ac) | fix(pickers): call Mac picker history Closed and share one untitled section | [bob-cli-11y](README.md) | 2026-12-23 00:39:21 EST |
| bob-cli--plans | [`bob-cli--plans@2b84c21`](https://github.com/bobs-org/bob-cli--plans/commit/2b84c21ef9e206fe64c9c2d72b5f779ca5709ab8) | chore(plans): mark the task picker scope epic and closeout done | [bob-cli-11y](README.md) | 2026-12-23 02:00:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11y.6--2][1] | Confirm parent epic bob-cli-11y was not closed | 1 |
| read-by | [agent:bob-cli-11y.8][2] | Epic context, notes, and siblings | 1 |
| read-by | [agent:bob-cli-11y.land][3] | Need the parent link | 2 |
| read-by | [agent:bob-cli-11y.land--3][3] | Confirm nothing new before closing | 1 |
| read-by | [agent:bob-cli-11y.land--6][3] | Confirm nothing new before closing | 1 |
| read-by | [agent:bob-cli-12a--1][4] | Check whether the docs-check failures are resolved before reporting | 1 |
| read-by | [agent:bob-cli-12a--code][4] | Need the epic scope: its decision record names a docs page that does not exist | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.6.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.8/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-11y.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12a.md

<!-- sase:referenced-by:end -->
