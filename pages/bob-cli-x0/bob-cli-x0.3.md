# Bead: bob-cli-x0.3 — ⌘P picker card, scope token, and panel lifecycle (bob-mac-capture)

[Bead Pages](../README.md) / [bob-cli-x0](README.md) / bob-cli-x0.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8y.plan.md) · **Assignee:** `bob-cli-x0.3` · **Size:** medium
**Created:** 2026-12-11 08:07:57 EST · **Closed:** 2026-12-11 12:33:01 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

## Description

panel: in bob-mac-capture's app target, route ⌘P to a Change-Parent-styled picker card, hold the scope filter in RefsPanelModel with full kind-scope lifecycle parity (token, Backspace peel, Ctrl-C, remembered view), meet the refresh-correctness criteria, add the ⌘K/footer/empty-state/VoiceOver surfaces and the older-bob banner, update docs/refs.md and docs/keyboard.md, and land through macOS CI.

## Notes

[2026-12-11T16:07:44Z · bob-cli-x0.3] PROPOSED FOLLOW-UP: Add a decisions-web record for ref scope membership — "Reference scope membership is bob's parent walk (parent_chain), hybrid with the direct parent"; cite plan 202612/refs_cmd_p_scope_filter.md, its research label, and the landed bob-cli x0.1 and bob-mac-capture x0.2/x0.3 commits (memory_scope_decision_record = no, so the panel worker did not write it).

[2026-12-11T16:07:51Z · bob-cli-x0.3] PROPOSED FOLLOW-UP: Preselect the selected reference's parent in the ⌘P scope picker on an unfiltered empty query — plan P2 deferred this; today "All references" is preselected and Return just closes.

[2026-12-11T16:07:57Z · bob-cli-x0.3] PROPOSED FOLLOW-UP: Split or trim bob-mac-capture docs/refs.md and docs/keyboard.md — both sit at the 6000-word reference-tier cap (5999 each after x0.3), so the next Bob Refs doc change fails just docs-check unless it removes words; x0.3 offset its additions by trimming duplicates (Settings bullet, NEW/Tabs restatements, dropped-prior rationale).

[2026-12-11T17:33:01Z · bob-cli-x0.3--1] Verified: bob-mac-capture commit 063879300a7ac14e21087dd0c6ba1c87a27b4011 (feat(refs): add the ⌘P scope filter card, token, and panel lifecycle) is on origin/master, and its post-push exact-SHA ci.yml run 48830209682 passed (macOS 26 SwiftPM: success). Before landing, Scripts/macos-ci-check runs 48812141762 and 48821479477 passed every macOS step (6359 tests, 0 failures, all 26 RefsScopeFilterPanelTests ran). athena just portable-check passed (no lint findings on changed lines; 3368 tests, 0 failures). The Mac scratch copy passed bundle.sh and typecheck-tests for all four test targets, and the scratch copies were removed. just docs-check passed (docs/refs.md 5993 words, docs/keyboard.md 5999, both under the 6000 reference cap). The glossary:ref-panel strand now covers ⌘P and the scope token, as the epic allowed. Three PROPOSED FOLLOW-UP notes are left for the land agent: a decisions record on scope membership, preselecting the selected ref's parent in the picker, and splitting or trimming the at-cap docs pages. No epic symbols remained. The parent epic bob-cli-x0 was not touched.

## Dependencies

- **Depends on:** [bob-cli-x0.1](bob-cli-x0.1.md) ✓ · ⧖ 2026-12-11
- **Depends on:** [bob-cli-x0.2](bob-cli-x0.2.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.3.md) | [bob-cli-x0.3](bob-cli-x0.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a680503`](https://github.com/bobs-org/bob-cli/commit/a6805039e7c86279706cbdb2f8096fc9759ed273) | docs(memory): name the ⌘P scope filter in glossary:ref-panel | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:53:35 EST |
| bob-mac-capture | [`bob-mac-capture@0638793`](https://github.com/bobs-org/bob-mac-capture/commit/063879300a7ac14e21087dd0c6ba1c87a27b4011) | feat(refs): add the ⌘P scope filter card, token, and panel lifecycle | [bob-cli-x0.3](bob-cli-x0.3.md) | 2026-12-11 11:54:08 EST |
