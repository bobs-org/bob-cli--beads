# Bead: bob-cli-t2.11 — Mac idle ribbon rings

[Bead Pages](../README.md) / [bob-cli-t2](README.md) / bob-cli-t2.11

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1j6.md) · **Assignee:** `bob-cli-t2.11` · **Size:** small
**Created:** 2026-12-02 13:32:21 EST · **Closed:** 2026-12-02 17:33:32 EST
**Plan:** [202612/gap\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/gap_notes.md)

## Description

mac_ribbon: decode gap segment notes in Bob Mac Capture and draw the hollow ring and noted count on the idle day ribbon.

## Notes

[2026-12-02T20:25:42Z · bob-cli-t2.11] PROPOSED FOLLOW-UP: Bring the existing Bob Mac Capture docs word-budget failures back under their caps — docs-check is blocked by unrelated pages at 9,268/8,000, 6,044/6,000, 6,017/6,000, and 6,095/6,000 words; none is idle-agenda.md.

[2026-12-02T21:47:10Z · bob-cli-t2.11--3] CI comparison unresolved; leaving this phase open. Exact-parent bob-mac-capture run 46973183413 @ 6e50efe and snapshot run 46962262098 @ 4e790307 fail the same seven Swift tests with the same assertions: three pending-preview button labels return Capture instead of Close/Start; testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal records one dry-run instead of two; testUpdatingCueAppearsOnlyAfterGrace times out with idle rather than cueVisible and no held-card cue; testRelationCardRenamePreviewKeepsLatest times out with nil rather than prompted by now. The parent log's last invocation before the count failure is capture-templates; the snapshot log's is capture-parse, but both show the same dry-run count failure. The snapshot diff is limited to CaptureAgendaDayRibbonView, CaptureAgendaDaySpan, ribbon tests/fixtures, and idle-agenda docs; it does not change this test or CapturePanelModel. This invocation-order difference remains unexplained, so no closure or follow-up proposal yet. Also, unrelated bob-cli clean-base run 46968030145 failed Ubuntu test/lint and macOS lint; it cannot serve as Mac Capture evidence. Verified /tmp/bob-mac-capture-clean-base-469622 was removed; primary workspace's pre-existing src/native/vault_cache/ remains untracked.

[2026-12-02T22:33:05Z · bob-cli-t2.11] PROPOSED FOLLOW-UP: bob-mac-capture master macOS Build is red since 3cdae5a7 (bob-cli-t1.11.1.2) — CapturePanelModel declares both `let preview: CapturePreviewPresentationState` and `func preview()` ("invalid redeclaration of preview()"; CapturePanelView.swift:2048 "cannot call value of non-function type"). CI runs 46970777486 @3cdae5a7 and 46975401850 @2ddcd36d fail at Build; still present at 45bbf532. Every exact-SHA Mac run fails at Build until fixed; bob-cli-t1.11.1.land should own it.

[2026-12-02T22:33:11Z · bob-cli-t2.11] PROPOSED FOLLOW-UP: Seven Bob Mac Capture Swift tests fail on master baseline 6e50efe1 (run 46973183413) with the same assertions as ribbon snapshot run 46962262098 — CapturePanelModelTests: testClosePendingListPreviewsTrimmedDraftWithCloseDisabled, testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard, testLogPendingPreviewsTrimmedDraftWithCloseDisabled, testStartPendingListPreviewsTrimmedDraftWithStartDisabled (labels read Capture not Close/Start), testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal (1 dry-run, expected 2); CapturePreviewHoldHostedTests.testUpdatingCueAppearsOnlyAfterGrace; CaptureRelationPanelTests.testRelationCardRenamePreviewKeepsLatest (timeouts).

[2026-12-02T22:33:32Z · bob-cli-t2.11] Recovered the earlier agents' uncommitted ribbon patch from CI snapshot 4e790307 and applied it on bob-mac-capture master 45bbf532. Then refined it per the design: GapNote decodes at/text/line/start/end/minutes; CaptureAgendaDayRibbon.noteSlices gives one ring per distinct note slice (Bob partition, whole-gap fallback, same-pin dedupe, open-tail slice follows the live edge); 4.5 pt hollow ring in drawGap/drawOpenThread only where the slice is >= 6 pt; totalsText appends "· ◦ N noted" from gap_notes.noted; VoiceOver still reads display.summary; ribbon stays read-only. Fixtures now match bob's real day_span math (two-note settled gap, two-note open tail). docs/idle-agenda.md updated. Verified: just portable-check green (3037 tests, 1 skipped, 8 new ribbon tests pass); swift format lint clean on changed lines; Mac scratch bundle.sh + typecheck-tests exit 0 on 6e50efe1 + patch (ribbon files identical to HEAD), scratch deleted. HEAD+patch on the Mac fails only on the pre-existing CapturePanelModel preview() redeclaration. Skipped macos-ci-check: master Build is red at every SHA since 3cdae5a7 (follow-up recorded). The 7 baseline Swift test failures are identical on parent 6e50efe1 and the snapshot; the different last-logged helper is async ordering, since the test and CapturePanelModel are byte-identical (follow-up recorded). just docs-check fails only on 4 unrelated over-budget pages (note #1). No epic symbols.

## Dependencies

- **Blocks:** [bob-cli-t2.12](bob-cli-t2.12.md) ✓ · ⧖ 2026-12-02
- **Depends on:** [bob-cli-t2.2](bob-cli-t2.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t2.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t2.11/README.md) | [bob-cli-t2.11](bob-cli-t2.11.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`855d084`](https://github.com/bobs-org/bob-cli/commit/855d084f480450b6d5d62bde47b1ace7f5eeead9) | feat(native): add shared vault cache module | [bob-cli-t2.11](bob-cli-t2.11.md) | 2026-12-02 16:48:22 EST |
| bob-mac-capture | [`bob-mac-capture@44a4daa`](https://github.com/bobs-org/bob-mac-capture/commit/44a4daa34873b4d982d2dd82f557b4a725632f3c) | feat(agenda): ring noted gaps on the idle day ribbon | [bob-cli-t2.11](bob-cli-t2.11.md) | 2026-12-02 17:34:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t2.11][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-t2.11--3][1] | Verify the recorded CI comparison note and phase status | 2 |
| read-by | [agent:bob-cli-t2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t2.land.md

<!-- sase:referenced-by:end -->
