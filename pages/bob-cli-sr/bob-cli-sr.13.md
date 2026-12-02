# Bead: bob-cli-sr.13 — Bob Mac Capture clip targets, grouped cards, and clip\_changed

[Bead Pages](../README.md) / [bob-cli-sr](README.md) / bob-cli-sr.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.72.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.72.linker.w0.md) · **Assignee:** `bob-cli-sr.13` · **Size:** medium
**Created:** 2026-12-01 12:12:53 EST · **Closed:** 2026-12-02 15:02:25 EST
**Plan:** [202612/capture\_clip\_line\_owned.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_clip_line_owned.md)

## Description

mac-clip-destinations: in bob-mac-capture, decode `clips[]` and block-row `clip` provenance. Clip card headers name the target, several sites share one grouped card with thumbnails deduped by saved path, and in-place text is not repeated. Submit passes the previewed digest, and `clip_changed` refreshes the preview. Gate the work on macOS CI.

## Notes

[2026-12-02T18:44:17Z · bob-cli-sr.13] PROPOSED FOLLOW-UP: Bob clips[].target disagrees with the % menu destination for existing-task requirement sites — for the draft `@dev+gap-time` / `- [ ] Fix issue %c`, Bob reports clips[0].target "notes on dev" while the directive menu says "under “Fix issue” · requirement" (clip_target_label keys off the item kind, not the anchor line). The Mac renders the target verbatim (decisions:mac-capture-is-a-thin-client), so the Clip card names the wrong place until Bob fixes the label; fixture Tests/Fixtures/clip-block-rows.json in bob-mac-capture reproduces it.

[2026-12-02T18:44:23Z · bob-cli-sr.13] PROPOSED FOLLOW-UP: bob-mac-capture Scripts/generate-directive-fixtures.sh cannot run to completion against bob master — on Linux the %c<N> history agreement check fails, and its completion-token assertion still expects ["%c","%n","%t"]. sr.13 generated its new clip-sites-*/clip-block-rows fixtures by running the new cases in a scratch copy without the history cases, and spliced clips/clip_sha256 into the existing clip-* fixtures. Related to bob-cli-ge (stale grammar fixtures and generator floors), which does not cover these two failures.

[2026-12-02T20:02:05Z · bob-cli-sr.13] PROPOSED FOLLOW-UP: bob-mac-capture master eb6d9ef4 (bob-cli-t1.10 "hold the last-good preview card") is red on macOS CI — run 46948177389 fails CapturePanelModelTests testClosePendingListPreviewsTrimmedDraftWithCloseDisabled / testLogPendingPreviewsTrimmedDraftWithCloseDisabled / testStartPendingListPreviewsTrimmedDraftWithStartDisabled / testInvalidBareXSelectionBlocksSubmissionAndClearsStaleCard (primaryActionTitle "Capture" instead of "Close"/"Start" — previewAuthorizesActions vetoes the pending card), testPastSegmentSubmitGuardsPreviewWindowsAndRefreshesOnRefusal (1 refresh instead of 2), and CapturePreviewHoldHostedTests testUpdatingCueAppearsOnlyAfterGrace (hold state idle, cue never appears). The sr.13 snapshot run 46951894765 fails exactly these six and nothing else; no bead tracks them.

[2026-12-02T20:02:25Z · bob-cli-sr.13] bob-mac-capture (uncommitted until finalize, rebased onto master eb6d9ef4): decodes clips[], block-row clip provenance, and clip_sha256; Clip card headers name Bob's target verbatim; multi-site items share one grouped card with saved-path thumbnail dedupe; text already shown in place (preview_rows clip rows or block clip provenance) is dropped from the card; BlockDiffCard tints clip rows with the Clip-card band and marks run starts with the clipboard glyph (VoiceOver 'clipboard:'); submit passes --expect-clip-sha256 only from a same-draft/same-executable preview that reported a well-formed digest; clip_changed keeps panel and draft, refreshes the preview, and shows the quiet notice. New fixtures clip-sites-lines/image/not-read and clip-block-rows from bob 0.6.0 @ c45aaa5f; clips/clip_sha256 spliced into 11 existing clip-* fixtures; docs/capture-previews.md updated. Verified: athena swift format lint clean on changed lines + portable swift test 3025 tests 0 failures; Mac Scripts/bundle.sh + just typecheck-tests pass; macOS CI snapshot run 46951894765 — Lint and Build ok, all clip tests pass (CaptureClipDestinationsHostedTests x4, CaptureClipDestinationTests x16, CaptureClipPresentationTests, CaptureClipPreviewHostedTests, BobProcessClientTests digest test); the only Test failures are the six that fail identically on clean master eb6d9ef4 (run 46948177389, from bob-cli-t1.10) — recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Depends on:** [bob-cli-sr.11](bob-cli-sr.11.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.12](bob-cli-sr.12.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sr.4](bob-cli-sr.4.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sr.13](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md) | [bob-cli-sr.13](bob-cli-sr.13.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@4fedae8`](https://github.com/bobs-org/bob-mac-capture/commit/4fedae8c4d5a6e27ba73e1b2d1c305ccca224fe3) | feat(capture): name clip targets, group clip sites, and guard stale clipboards | [bob-cli-sr.13](bob-cli-sr.13.md) | 2026-12-02 15:03:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sr.12][1] | Check downstream Mac phase expectations for block-row clip provenance | 1 |
| read-by | [agent:bob-cli-sr.13][2] | Need the phase scope and design file | 1 |
| read-by | [agent:h7][3] | Check status of in-progress phases for the %c user guide | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.12/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sr.13/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.h7/README.md

<!-- sase:referenced-by:end -->
