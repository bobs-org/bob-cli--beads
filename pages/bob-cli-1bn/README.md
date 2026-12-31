# Bead: bob-cli-1bn — Mac question previews show Markdown marks in answers and notes instead of styling them

[Bead Pages](../README.md) / bob-cli-1bn

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1az.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-1az.1.land/README.md) · **Size:** small
**Created:** 2026-12-31 10:30:42 EST

## Description

In Bob Mac Capture, the question previews show an answer as plain text, so `` Run `bob pair`. `` shows its backticks. The Markdown section of the record card styles the same answer as code.

`Sources/BobMacCapture/CaptureQuestionPreviewViews.swift` uses `Text(verbatim:)` for the answer in `CaptureQuestionCloseBanner` and `CaptureQuestionDeclinedBanner`, and for each note in `CaptureQuestionDetails`. The notes were drawn this way before epic bob-cli-1az.1. The epic added the answers to the two banners.

Style inline Markdown in all three, with the renderer the other preview cards use. Keep the VoiceOver labels in plain words. Check the CI render `capture-no-record-question-declined-unread`.

Proposed by bob-cli-1az.1.6 (note 1).

---

\## Bug

- **Location:** `bob-mac-capture Sources/BobMacCapture/CaptureQuestionPreviewViews.swift`

Type !note:id for a question whose answer is: Run `bob pair`. Add - record:: no. The banner shows the backticks. The CI render capture-no-record-question-declined-unread shows it too.

Answers with code or emphasis are harder to read in the panel. Nothing written to the vault is affected.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1bn: Mac question previews show Markdown marks in answers and notes instead of styling them [open]"]
```
