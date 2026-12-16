# Bead: bob-cli-yz.7 — Bob Mac Capture presents tags (grammar ≥ 50)

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.7` · **Size:** medium
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 22:35:03 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-mac-capture: in bob-mac-capture, decode the task_tag rows, span hue, and auto_apply; reuse the TypeExpansionArm stack; paint the two-part spans; render a compact, bounded, scrollable TAGS menu; retire the off_clock mapping; gate on grammar ≥ 50; watch the exact-SHA macOS CI run to green.

## Notes

[2026-12-16T03:34:46Z · bob-cli-yz.7] PROPOSED FOLLOW-UP: Split the Mac Capture completion docs before the next menu lands — bob-mac-capture docs/capture-panel.md, docs/protocol.md, and docs/keyboard.md each sit at exactly 6000 words, the bob-cli docs lint error cap for reference pages; yz.7 had to trim existing rows to add one task-tag row and pointer, so the next Mac completion feature should first move the completion-menu bullets of capture-panel.md (and the matching protocol compatibility rows) into their own reference page.

[2026-12-16T03:35:03Z · bob-cli-yz.7] bob-mac-capture now presents %o:<tag> (grammar 50). It decodes the task_tag candidate fields (tag, hue, accelerator, disabled_reason) and span hue/tag with tolerant decodeIfPresent, gated by CaptureGrammarGate.supportsTaskTags. CaptureTypeExpansionContext.isTaskTag admits the TAGS menu to the existing TypeExpansionArm stack (undo group, peel, cmd-Z, overtype absorbing letters and _ with no trailing Space, ~350 ms Return grace, held Return). task_tag_sigil/task_tag join completionSpanKinds and completionNeeds; %o: paints receded teal and the name in Bob hue (muted secondary when absent); the off_clock mapping is retired (older Bob paints neutral). A new compact TAGS menu (38 pt rows, hue-tinted #name pill, summary line, accelerator underlined at its segment, greyed disabled rows with Bob reason, personal caption, pinned header/footer, bounded 300 pt row viewport that scrolls past six rows) replaces the generic list only for grammar >= 50. Real-bob fixtures come from Scripts/generate-task-tag-fixtures.sh (bob-cli b995d3e1), replayed by fake-bob under FAKE_BOB_TASK_TAGS. Verified: just portable-check on athena (3424 tests, 0 failures, incl. 21 CaptureTaskTagTests); scratch bundle.sh + typecheck-tests on the mac (all four test targets PASS); just docs-check and just check-scripts green; Scripts/macos-ci-check on the exact final tree passed every macOS step (run 49706183743, snapshot 0b00f5ac), including 20 CaptureTaskTagHostedTests (arm, segment/two-letter keys, absorption, peel+undo, cmd-Z suppression, paste, Return grace, armed Tab, held Return, exact/agent-signed menus, Stage-1 row, bare %o, ; typo, 100-tag bound, grammar-49 fallback, editor paint) and 3 CaptureTaskTagDesignTests (hosted height == shell viewport at 1/6/20/100; renders reviewed). Docs: new docs/task-tags.md page plus protocol row and capture-panel pointer. A staged monitor watches the post-push exact-SHA macOS run.

[2026-12-16T04:16:24Z · bob-cli-yz.7--1] Post-push macOS CI is green: bob-mac-capture commit 5248f317aa475d4df3ac65f1cea4456796d48c9f passed CI run 49711455702 (macOS 26 SwiftPM, conclusion success).

## Dependencies

- **Depends on:** [bob-cli-yz.5](bob-cli-yz.5.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-yz.7.md) | [bob-cli-yz.7](bob-cli-yz.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@5248f31`](https://github.com/bobs-org/bob-mac-capture/commit/5248f317aa475d4df3ac65f1cea4456796d48c9f) | feat(capture): present the %o:\<tag\> TAGS menu and expand tags (grammar 50) | [bob-cli-yz.7](bob-cli-yz.7.md) | 2026-12-15 22:36:41 EST |
