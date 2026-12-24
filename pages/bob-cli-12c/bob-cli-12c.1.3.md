# Bead: bob-cli-12c.1.3 — Make slash always hash and backslash always percent

[Bead Pages](../README.md) / [bob-cli-12c.1](bob-cli-12c.1.md) / bob-cli-12c.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-12c](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.md) · **Assignee:** `bob-cli-12c.1.3` · **Size:** medium
**Created:** 2026-12-21 22:15:49 EST · **Closed:** 2026-12-23 20:23:15 EST
**Plan:** [202612/ctrl\_f\_go\_to.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ctrl_f_go_to.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-14f][1] | The upcoming alias change may touch this existing legacy grammar case. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-14f/README.md

<!-- sase:links:end -->

## Description

alias-flip: In bob-cli, remove the `/` and `//` Go To grammar and the line-start alias exceptions, bump the grammar to 55, and update Mac fixtures, docs, and accepted memory.

## Notes

[2026-12-23T13:36:10Z · bob-cli-12c.1.3] Progress: code, tests, docs, glossary (capture-alias, capture-panel, capture) and Mac fixtures/tests/docs are done but not yet landed. The grammar is 59, not the planned 55: upstream had already used 55-58. On the tree rebased onto bob-cli a9c365192 and bob-mac-capture 816e2bfd: bob-cli `just check`, `just docs-check`, `just check-scripts` pass; Mac portable build, tests, format lint and docs-test pass; bundle.sh and typecheck-tests passed on the mac before that rebase. Lanes, athena interleaved A/B, installed 2152ba1 vs this release build, p50/p95 ms: rewrite-alias 5.8/6.7 -> 5.2/6.0; item-start rewrite 5.6/6.3 -> 5.1/5.7; parse-plain 8.6/10.3 -> 7.3/8.4; complete-slash (--goto tasks) 179.2/192.0 -> 180.4/201.8 with identical bytes; complete-percent 11.4/12.4 -> 10.2/11.0. No regression; these are athena floors, not Mac acceptance.

[2026-12-23T13:36:18Z · bob-cli-12c.1.3] PROPOSED FOLLOW-UP: bob-mac-capture MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration is flaky on Linux — it failed once in a parallel portable run and once in 3 isolated runs ("Condition did not become true before timeout", MeetingNotesSessionTests.swift:66), then passed twice alone and in two later full parallel runs. This phase does not touch meeting notes.

[2026-12-23T15:30:48Z · bob-cli-14h--code] The Go To keys change in bob-cli-14h (Mac commit "fix(capture)!: give Control-F back to the caret…", in CI now). Control-F opens Go To only over an empty draft (no characters at all) and otherwise moves the caret. Control-Shift-F opens Go To over any draft. In the open card either key switches Tasks and Notes. Please match this in your docs, on-screen text, tests and the capture-panel glossary strand: keep bob-cli-14h's wording there instead of "Ctrl-F over the retained draft", and use Control-Shift-F in any hosted test that opens Go To over a draft. keyboard.md, capture-panel.md and task-pickers.md sit within 1-9 words of the 6000-word docs-check budget. A strand edit also needs `just docs-gen`, which rewrites docs/reference/glossary.md.

[2026-12-23T16:32:46Z · bob-cli-12c.1.3--1] Progress: still not landed. macOS CI run 51346158042 never tested this change: GitHub found no hosted Mac in 5 attempts, so the macos job was cancelled before any step ran. Both repos were then fast-forwarded under the change, without conflicts, to bob-cli b4d68bf2f and bob-mac-capture 7f81b07d. On those trees bob-cli fmt, clippy, 17,771 tests, docs-check and check-scripts pass; Mac format lint, build, 3,996 Linux tests (2 skipped) and check-scripts pass; the item-start fixtures match a fresh bob byte for byte. Grammar 59 is still free. Because of note 3, three lines that tied Ctrl-F to an existing draft (docs/capture.md, docs/reference/capture-syntax.md, glossary capture-panel) now read true both before and after bob-cli-14h. macOS CI is being retried.

[2026-12-23T19:41:16Z · bob-cli-12c.1.3--2] Progress: macOS CI ran for the first time (run 51383519711) and found a real bug; the change is still not landed. Ten tests in CaptureHashAliasTests and CaptureHashAliasDoubleTapTests failed because a `/` typed into a blank draft stayed `/`. Cause: noteSeparatorToggleIntentIfEligible in CapturePanelController.swift still skipped the rewrite there, from when `/` opened Go To. That guard is removed. testBlankDraftSlashRecordsNoRewriteAndOpensNoPicker pinned the old rule; it is now testBlankDraftSlashAsksOldBobAndStaysLiteralWithoutAPicker and replays a bob before grammar 59.
Both repos were fast-forwarded (bob-cli 0ad02d157, bob-mac-capture 76b4b681). bob-cli-14h overlapped in five files; its Go To wording was kept, with the new slash and backslash wording.
Checks on those trees. On the Mac: app build, typecheck-tests, bundle, and 1,105 app tests near this change, no failures. This used a stand-in for XCTest, so it does not replace CI. On athena: Mac format lint, 4,009 Linux tests (2 skipped) and check-scripts pass; bob-cli fmt, clippy, both docs gates, check-scripts and the fixture comparison pass; 17,770 bob-cli tests pass and one fails, the known flake bob-cli-157. bob-cli upstream then gained b584263ce and 0ef190b33, which share no file with this change; grammar 59 is still free.

[2026-12-23T19:49:16Z · bryanbugyi34@gmail.com] Finish this work up already. It's been almost 8 hours.

[2026-12-23T23:36:48Z · bob-cli-12c.1.3--3] Progress after note 6: still not landed, but both trees are merged and checked, and only macOS CI is left. The grammar is now 60, because bob-cli-153 landed as 59 while this waited; tests, docs, Mac fixtures and both commit messages say 60, and FAKE_BOB_GRAMMAR_58 is now FAKE_BOB_GRAMMAR_59. Both repos were fast-forwarded (bob-cli e5b7ee521, bob-mac-capture ec2cb5b3). bob-cli `sase tool run check`, docs-check and check-scripts pass. The full check ran on 07f813051; after it only capture-syntax.md changed here, and upstream only added a docs test. On athena the Mac repo's portable-check (4,011 tests, 2 skipped), check-scripts and docs-check pass. On the Mac the merged app builds, type-checks and passes 1,106 nearby app tests, using a stand-in for XCTest; bundle.sh last passed two small upstream commits earlier. Stopped CI run 51422014316 never got a hosted Mac, so it tested nothing. The Mac repo's AGENTS.md says nothing waives macos-ci-check before landing, and note 6 does not mention skipping it, so CI was started again. A note that says to land without waiting for CI will be followed. Seen again: the flaky MeetingNotesSessionTests.testLateListCannotReplaceNewerChooserGeneration from note 2 failed once on athena, then passed 4 of 4 alone and in the next full run.

[2026-12-24T01:13:36Z · bob-cli-12c.1.3--4] Pre-landing macOS CI is green: run 51465205404, every required job and step, on exactly the Mac files being landed (base ec2cb5b3). bob-cli was fast-forwarded twice more without conflicts, to 48231f489 and then the docs-only ef32aed18. sase tool run check and check-scripts passed on 48231f489; docs-check, the Mac docs gate and the cargo docs tests passed on ef32aed18; the item-start fixtures match a fresh bob byte for byte. Grammar 60 is still free. Both repos are being committed now; the bead closes once macos-ci-check --landed passes.

[2026-12-24T01:23:15Z · bob-cli-12c.1.3--5] Landed and verified. `/` always types `#` and `\` always types `%`, including at the start of a capture; grammar revision 60.
Landed commits: bob-cli ee4d21a071ea2c8e735dbe9dedd5289951509cf3 and bob-mac-capture dac3d8a3fdefd917b3af390062508f6740ab03e8, both on origin/master.
macOS CI: pre-landing run https://github.com/bobs-org/bob-mac-capture/actions/runs/51465205404 is green on every required job and step. After landing, `Scripts/macos-ci-check --landed` passed (exit 0) because the landed commit has the same files (tree 8d38dfb9d468) as that run. It did not wait for the landed commit's own master run, https://github.com/bobs-org/bob-mac-capture/actions/runs/51480588207, which still checks the bundle stamp and was in progress at close.
bob-cli: `sase tool run check` and check-scripts passed on 48231f489; docs-check and the cargo docs tests passed after the later docs-only ef32aed18. bob-cli's own master CI for ee4d21a07 was also still running at close.
The item-start fixtures match a fresh bob byte for byte, and the Mac docs gate passed.
Open follow-up for the land agent: the flaky MeetingNotesSessionTests test proposed in note 2.

## Dependencies

- **Depends on:** [bob-cli-12c.1.2](bob-cli-12c.1.2.md) ✓ · ⧖ 2026-12-21
- **Blocks:** [bob-cli-158](../bob-cli-158/README.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-12c.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.3.md) | [bob-cli-12c.1.3](bob-cli-12c.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ee4d21a`](https://github.com/bobs-org/bob-cli/commit/ee4d21a071ea2c8e735dbe9dedd5289951509cf3) | feat(capture)!: make slash always type hash and backslash always type percent | [bob-cli-12c.1.3](bob-cli-12c.1.3.md) | 2026-12-23 20:14:24 EST |
| bob-mac-capture | [`bob-mac-capture@dac3d8a`](https://github.com/bobs-org/bob-mac-capture/commit/dac3d8a3fdefd917b3af390062508f6740ab03e8) | fix(capture): type \`#\` for a slash that starts a draft, as bob now does | [bob-cli-12c.1.3](bob-cli-12c.1.3.md) | 2026-12-23 20:14:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-12c.1.3--4][1] | Review bead changes before landing | 2 |
| read-by | [agent:bob-cli-13b.land][2] | Check whether the current alias change owns the failed item-start hash test | 1 |
| read-by | [agent:bob-cli-14h--1][3] | Check whether the overlapping phase landed | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-12c.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-13b.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-14h.md

<!-- sase:referenced-by:end -->
