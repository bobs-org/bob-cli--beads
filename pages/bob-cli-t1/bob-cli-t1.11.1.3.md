# Bead: bob-cli-t1.11.1.3 — Isolate completion and picker observation

[Bead Pages](../README.md) / [bob-cli-t1.11.1](bob-cli-t1.11.1.md) / bob-cli-t1.11.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t1.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.md) · **Assignee:** `bob-cli-t1.11.1.3` · **Size:** medium
**Created:** 2026-12-02 14:06:08 EST · **Closed:** 2026-12-02 16:30:30 EST
**Plan:** [202612/capture\_main\_actor.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_main_actor.md)

## Description

completion_state: move inline completion and picker presentation into a scoped observable owner; migrate picker, menu, focus, and sizing consumers and finish the shell observation boundary so hot child changes do not broadcast through CapturePanelModel.

## Notes

[2026-12-02T21:30:10Z · bob-cli-t1.11.1.3] completion_state implemented: CaptureCompletionState owns completionResponse/selectedCompletionIndex/fileUnderActive/picker/pickerPresentation/pickerChip/presentedAliasTip; model forwards without republishing; shell projections (completionShellVisible/pickerShellVisible/pickerChipShellVisible + context/count/tip/budget) refresh on completion and modal/record changes. Views migrated: CompletionList, CapturePickerCard/FilterBar/RowView/DetailStrip/Chip (+PickerFooterHints), RecordCardView; root uses projections. Guards: testCompletionSelectionAndPickerFilterStayInCompletionOwner. Changed: Sources/BobMacCapture/{CaptureCompletionState.swift(new),CapturePanelModel.swift,CapturePanelView.swift,CapturePickerView.swift,RecordCardView.swift}, Tests/.../CapturePanelPublishTests.swift, docs/develop/architecture.md, bob-cli docs/develop/capture-performance.md. Verified: mac portable-check 3030 tests 0 failures; swiftc -parse clean on all touched files; CI lint ok. macOS build+tests unverified (base build red, see follow-ups). CI run 46973717303 snapshot 986dd7e337406b4d7260aeb281cea71c8590ff22.

[2026-12-02T21:30:18Z · bob-cli-t1.11.1.3] PROPOSED FOLLOW-UP: macOS CI Build fails identically on the clean base tree (3cdae5a7): Sources/BobMacCapture/CapturePanelModel.swift `let preview: CapturePreviewPresentationState` (line 832, added by preview_state phase) conflicts with pre-existing `func preview()` (base line 8750, snapshot line 8848) — `invalid redeclaration of preview()` plus the `model.preview()` cascade in CapturePanelView. No error references completion_state code; all 45 error lines are this pair repeated across build jobs. Run 46973717303 snapshot 986dd7e337406b4d7260aeb281cea71c8590ff22. A land/fixup pass must rename one side before any macOS build or hosted test can go green.

[2026-12-02T21:30:23Z · bob-cli-t1.11.1.3] PROPOSED FOLLOW-UP: docs-check lint fails on word budget for five untouched pages (docs/develop/plugins/validation.md, docs/reference/configuration.md, docs/reference/json-outputs.md, docs/reference/mac-capture/capture-previews.md, docs/reference/vault-format.md) in both the bob-cli checkout and the mac docs harness; the touched runbook row (capture-performance.md) adds no failure. Same class of clean-base failure already recorded on closed bob-cli-t1.11.1.1/1.1.2.

[2026-12-02T21:30:30Z · bob-cli-t1.11.1.3] completion_state done: completion/picker presentation isolated in CaptureCompletionState with forwarding + deduped shell projections; CompletionList, picker card/filter/rows/detail/chip, picker footer hints, and record fallback observe the child; root observes only projections. Verified: mac portable-check 3030 tests/0 failures, swiftc parse clean, CI lint ok, new cross-domain publish test added. macOS build/test and docs word-budget gates fail identically on the clean base (recorded as PROPOSED FOLLOW-UPs); nothing relaunches this phase.

## Dependencies

- **Depends on:** [bob-cli-t1.11.1.2](bob-cli-t1.11.1.2.md) ✓ · ⧖ 2026-12-02
- **Blocks:** [bob-cli-t1.11.1.4](bob-cli-t1.11.1.4.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-t1.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md) | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`88a66f5`](https://github.com/bobs-org/bob-cli/commit/88a66f5a8ac5d62ab4fe2884ec6a17180920263c) | docs(capture): record completion\_state isolation runbook row | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2026-12-02 16:31:38 EST |
| bob-mac-capture | [`bob-mac-capture@2ddcd36`](https://github.com/bobs-org/bob-mac-capture/commit/2ddcd36d76ca50fa87dbdf13432fce4fb97681d1) | refactor(capture): isolate completion\_state ownership from panel projections | [bob-cli-t1.11.1.3](bob-cli-t1.11.1.3.md) | 2026-12-02 16:32:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-t1.11.1.3][1] | need child phases status | 2 |
| read-by | [agent:bob-cli-t1.11.1.land--5][2] | Confirm four child phases closed and capture verified notes before landing t1.11.1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-t1.11.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t1.11.1.land.md

<!-- sase:referenced-by:end -->
