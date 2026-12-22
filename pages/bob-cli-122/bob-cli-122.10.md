# Bead: bob-cli-122.10 — Bring the machine menu to Bob Mac Capture

[Bead Pages](../README.md) / [bob-cli-122](README.md) / bob-cli-122.10

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.10` · **Size:** medium
**Created:** 2026-12-21 16:10:21 EST · **Closed:** 2026-12-22 06:23:46 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

## Description

mac: render Bob's MACHINE menu, machine color, and typed chain, and read marker bounds from Bob so recipe editing keeps working.

## Notes

[2026-12-22T05:56:39Z · bob-cli-122.10] Work state (uncommitted in linked repo bob-mac-capture, on 19affd81): MACHINE menu, machine hue, runs on/stays on preview line, typed %o:agent -> %sase: chain as its own undo step, marker-bound recipe editing on grammar 54, literal %sase:  match kept for older Bobs. Evidence so far: athena full swift test 3702 tests, 0 failures, 2 skipped; Mac scratch debug build; hosted SaseMachineHostedTests (22) plus 638 neighbouring hosted tests ran on the Mac through a throwaway XCTest stand-in, 0 failures. Remaining: Scripts/macos-ci-check green, commit, exact-SHA macOS run green, then close.

[2026-12-22T05:56:54Z · bob-cli-122.10] capture-perf-report: the installed app (build 1006, before this change) kept only agenda spans in the last 3 days of Mac signposts, so there is no live typing sample. Scripted typing through fake-bob in debug builds, 592 keystrokes each, base 19affd81 sources vs this change: keystroke-to-paint p50 43.63 -> 42.27 ms, p95 63.69 -> 48.09 ms; preview-settled p50 60.77 -> 59.10 ms; apply-parse-ui p50 0.35 -> 0.34 ms; main-thread key handling p50 1.15 -> 1.11 ms. No regression. The %o:agent chain adds one more parse and completion pass after the tag lands, with zero debounce.

[2026-12-22T05:57:03Z · bob-cli-122.10] PROPOSED FOLLOW-UP: Bob dry-run JSON should carry the machine hue - capture --dry-run names machine and existing_sase_block.machine without a hue, so Mac Capture colors "stays on" from hues seen earlier in the session and shows a neutral dot when it has seen none.

[2026-12-22T05:57:11Z · bob-cli-122.10] PROPOSED FOLLOW-UP: Bob could send initial_selection none for sase_machine rows on an existing task whose recipe is present - Mac Capture withholds the preselected default itself so Return cannot move a stored recipe; other clients (see the note on bob-cli-122.6) still preselect athena.

[2026-12-22T05:57:19Z · bob-cli-122.10] PROPOSED FOLLOW-UP: a partly typed machine name (%sase:ap) parses with no needs and an unknown_sase_machine diagnostic, so clients dry-run it and get a failure while the menu is still filtering; a need on that parse would keep the preview calm, as the incomplete ^ picker already does.

[2026-12-22T05:57:28Z · bob-cli-122.10] PROPOSED FOLLOW-UP: docs/protocol.md in bob-mac-capture sits at the 6000-word reference cap (keyboard.md and capture-previews.md are within a few words), so the next contract row needs a split first.

[2026-12-22T05:57:35Z · bob-cli-122.10] Already tracked, not caused here: just docs-check fails only on published URLs for docs/block-id-prompt.md (noted on bob-cli-129.1.1); SaseLspStoreTests sase-menu timeout and the 1200 s CI test watchdog (noted on bob-cli-129.1.3); MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration flaked once in a loaded parallel run on athena and passed in two later full runs (noted on bob-cli-ur.4).

[2026-12-22T07:20:11Z · bob-cli-122.10--1] First CI gate (run 50986081716, tree on 19affd81): 6929 tests, 1 failure, the known SaseLspStoreTests "sase menu" flake tracked by bob-cli-12h; Bundle and later steps were skipped. The same test also failed on another branch (run 50989214950). The gate script itself exited 2 on a spent GitHub quota (already noted on bob-cli-129.1.3). Merged onto 5fbaf5fe (kept both sides in CaptureGrammarGate.swift and justfile; trimmed three docs pages back under the 6000-word cap). Re-verified on the merged tree: core suite 3724 tests 0 failures and lint clean on athena, Mac debug build and typecheck-tests, 31 hosted tests (SaseMachine + CaptureDraftDependency) 0 failures, check-scripts, full docs-check green on athena. Remaining: green CI gate, commit, exact-SHA macOS run green, close.

[2026-12-22T09:03:09Z · bob-cli-122.10--2] Second CI gate GREEN (run 50999520398, tree on 5fbaf5fe): every required step passed, including Test, Bundle, Launch smoke test, Install and reinstall. Master then moved by one commit (9b1d49c8, well materials); merged cleanly, overlapping only CapturePanelView.swift and docs/capture-panel.md. Re-verified on that merged tree: core suite 3724 tests 0 failures and lint exit 0 on athena; Mac debug build, typecheck-tests, 35 hosted tests (SaseMachine, CapturePanelWellSurface, CapturePanelTranslucency) 0 failures; script tests and full docs-check green. Landing now as "feat(capture): choose a SASE machine from the capture panel". Remaining: exact-SHA macOS run green, then close.

[2026-12-22T09:50:48Z · bob-cli-122.10--3] Landed as bob-mac-capture a78a96f8 (on master). Its exact-SHA macOS run 51017730346 got no hosted runner: attempt 1 was cancelled after 42 min queued with zero steps run ("not acquired by Runner of type hosted", macOS capacity). No code was tested, so nothing failed. macos-ci-check would not retry it because master has since moved (7381c60f, 64eb0e17), so attempt 2 was requested by hand with gh run rerun --failed. Remaining: attempt 2 green, then close.

[2026-12-22T11:23:46Z · bob-cli-122.10--4] Exact-SHA macOS CI GREEN for bob-mac-capture a78a96f8f9266580e05a3094f2c71c65115854e8 "feat(capture): choose a SASE machine from the capture panel": ci.yml run 51017730346, attempt 2 (attempt 1 never got a hosted runner). Every required step passed: check scripts, format lint, build, test, bundle, plist and signature, launch smoke test, install and reinstall. Test step: 6968 tests, 0 failures, 2 skipped, including 22 SaseMachineHostedTests and 21 SaseMachineTests; the bob-cli-12h "sase menu" flake passed. The next master commit, 7381c60f (run 51018535496), is green too. The commit is an ancestor of origin/master and no epic symbols are open. The full test run took 1107 s, about 93 s short of the 1200 s CI watchdog already noted on bob-cli-129.1.3. Follow-ups for the land agent are in notes 3-6. Not covered here: the live flow on both machines, which is bob-cli-122.11.

## Dependencies

- **Blocks:** [bob-cli-122.11](bob-cli-122.11.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.6](bob-cli-122.6.md) ✓ · ⧖ 2026-12-21
- **Depends on:** [bob-cli-122.8](bob-cli-122.8.md) ✓ · ⧖ 2026-12-21

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.10.md) | [bob-cli-122.10](bob-cli-122.10.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@a78a96f`](https://github.com/bobs-org/bob-mac-capture/commit/a78a96f8f9266580e05a3094f2c71c65115854e8) | feat(capture): choose a SASE machine from the capture panel | [bob-cli-122.10](bob-cli-122.10.md) | 2026-12-22 04:04:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.10--2][1] | Confirm landing requirements before committing the gated machine-menu work | 1 |
| read-by | [agent:bob-cli-122.11][2] | Check sibling phase notes for rollout state before live drills | 1 |
| read-by | [agent:bob-cli-122.6][3] | See what the Mac phase needs from the completion contract | 1 |
| read-by | [agent:bob-cli-122.7][4] | Check sibling phase notes for rollout prerequisites and leftovers | 1 |
| read-by | [agent:bob-cli-122.9][5] | Check follow-ups already recorded by sibling phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.10.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
