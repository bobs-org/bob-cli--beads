# Bead: bob-cli-1ax.1.4 — Robot, mark view, and agenda in the Mac app

[Bead Pages](../README.md) / [bob-cli-1ax.1](bob-cli-1ax.1.md) / bob-cli-1ax.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.4` · **Size:** medium
**Created:** 2026-12-29 23:10:16 EST · **Closed:** 2026-12-30 07:06:03 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

## Description

mac_agenda: decode marks, draw the robot and the shared mark view, and show them on every agenda task row.

## Notes

[2026-12-30T06:59:09Z · bob-cli-1ax.1.4] PROPOSED FOLLOW-UP: Align docs/task-link-marks.md unknown-kind rule with plan:202612/capture_panel_task_marks.md — docs/task-link-marks.md (line 193, Fields) currently states "A client must skip a mark whose `kind` it does not know", whereas the epic plan states "New kinds can use existing drawing fields without an app release. Fall back from glyph to symbol to text. Skip undrawable marks." bob-mac-capture follows the epic plan (decoding unknown kinds and drawing when glyph/symbol/text is usable, skipping only undrawable marks).

[2026-12-30T12:06:03Z · bob-cli-1ax.1.4--3] Landed in bob-mac-capture commit 024170fd4403ea4b22422dbf6bd50fc746ef4156 (feat(agenda): draw Obsidian task marks on agenda rows). Verification: (1) Local & hypnos: swift format lint (0 warnings on touched code), CaptureTaskMarkTests & TaskMarkToneTests passing, just check-scripts (bash -n + 199/199 tests passing), scratch ./Scripts/bundle.sh --identity '-' and ./Scripts/typecheck-tests.sh passing on hypnos across BobMacCaptureTests, BobMacCaptureInstallHelperTests, CaptureCoreTests, and RefsCoreTests (scratch copy deleted). (2) Pre-land macOS CI: Scripts/macos-ci-check run 52718220627 (https://github.com/bobs-org/bob-mac-capture/actions/runs/52718220627) passed (macos + scripts green); downloaded render-fixtures and visually verified all agenda-task-marks-* PNGs (full 760/620, folded 760/620, narrow 440/300, increased contrast 760/620 in light and dark) beside Obsidian light-100.png and dark-100.png references. (3) Landed macOS CI: Scripts/macos-ci-check --landed (monitor nzbe4ek0k69e, exit 0) verified master push run 52730163094 (https://github.com/bobs-org/bob-mac-capture/actions/runs/52730163094) at 024170fd4403ea4b22422dbf6bd50fc746ef4156 — required jobs macos (Build, Test 1/2, Test 2/2, Compare shards, Combine/Upload render fixtures, Lint Swift formatting, Bundle, Verify plist and signature, Launch smoke test, Install and reinstall) and scripts (Check scripts) all passed. (4) sase bead epic-symbols bob-cli-1ax.1.4 reported no --epic-symbol entries.

## Dependencies

- **Depends on:** [bob-cli-1ax.1.1](bob-cli-1ax.1.1.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.6](bob-cli-1ax.1.6.md) ◐ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.7](bob-cli-1ax.1.7.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [bob-cli-1ax.1.9](bob-cli-1ax.1.9.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.4.md) | [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@024170f`](https://github.com/bobs-org/bob-mac-capture/commit/024170fd4403ea4b22422dbf6bd50fc746ef4156) | feat(agenda): draw Obsidian task marks on agenda rows | [bob-cli-1ax.1.4](bob-cli-1ax.1.4.md) | 2026-12-30 05:23:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1ax.1.4--2][1] | Verify acceptance criteria for phase 1.4 before committing and staging landed CI | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.1.4.md

<!-- sase:referenced-by:end -->
