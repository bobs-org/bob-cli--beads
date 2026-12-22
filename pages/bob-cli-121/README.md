# Bead: bob-cli-121 — Capture panel see-through: frost always, Peek on demand

[Bead Pages](../README.md) / bob-cli-121

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9z.plan.md) · **Assignee:** `bob-cli-121.land`
**Created:** 2026-12-21 15:29:51 EST · **Closed:** 2026-12-22 02:24:09 EST
**Plan:** [202612/capture\_panel\_see\_through\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_see_through_1.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-12f][2] | Original checklist, reviewer screenshot and panel correction to assess after installation |
| related | [bead:bob-cli-12g][3] | A3 defers these controlled measurements and specifies rollback on a confirmed miss |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_see_through_1.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12f/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-12g/README.md

<!-- sase:links:end -->

## Description

The capture panel hides as little of the screen as possible while its contents stay at least as readable as today. A behind-window frost is always on and reverts to opaque under Reduce Transparency. A self-reverting hold-Option Peek makes the page behind readable on demand. Geometry, eye line, hotkeys, focus, and latency budgets are unchanged.

## Notes

[2026-12-21T21:49:36Z · dev-1d.1.land] DISCOVERED ISSUE: dev-1d.1.land reproduced an independent mounted docs lint failure at bob-cli 08889b4e + bob-mac-capture 34b27d18. bob_docs.markdown.count_words on docs/capture-panel.md gives 5939 at 94f719df, 6022 at 20b49106 (bob-cli-121.1 Appearance bullet), still 6022 at HEAD. This exceeds the 6000-word reference cap. Please restore headroom in the panel docs, preserving the new guidance.

[2026-12-21T22:04:25Z · bryanbugyi34@gmail.com] The transparency doesn't look great ATM. I haven't tested the 'peek' functionality yet (its not implemented yet). See the 🔒 20261221\_170214.png screenshot for context. The Epic Lander agent should do his best to fix this before landing.

[2026-12-22T04:23:16Z · bob-cli-121.land] LANDING AUDIT AND FOLLOW-UP TRIAGE. Both phases are closed done. Reviewed every note, four Mac commits (20b49106 frost, ed34dbaa and 7d2ea54a test repairs, 39541229 Peek) and tests. No NO COMMIT entries. GitHub confirms green push runs 50937878641 at 9700d631 including the frost repairs and 50960960780 at 39541229. Approved choices are intact (active popover default, both toggles, Option-alone 300 ms, 0.12 ghost, 140/90 ms, no memory changes). The Mac SASE and grammar changes through cc531abc, including delayed submission, and afc004b1 Pull-In still route after Peek restoration. No new CLI/JSON integration through 59e2e9850. Epic #1 resolved by afc004b1. capture-panel.md is now 5953 words and keyboard.md 5990. Strict build and offline links pass. No epic symbols and no parent. Epic #2 remains landing work. The 20b49106 screenshot shows almost identical editor, frame and agenda backgrounds with a yellow patch across them. The checked-in material choices still match that build. The Pull-In and five other outer card strokes ignore Increase Contrast and snippets lack an outline. The landing tale requests the approved material steps and adaptive borders, tests, docs and closeout. Do not close before verifying the correction.

All six proposals triaged via sase_new_task. 121.1 #1 (also .1 #4 and .2 #4) independently reproduced by just docs-check. +1 bob-cli-zb (plugin-apis 10737/8000 warning, ledger 6029/6000) and bob-cli-rs (navigation 6026/6000). DISCOVERED ISSUE evidence added on active bob-cli-122 (d838d338) and bob-cli-11y (36acd181) for the two hard failures. No duplicate. 121.1 #2 and 121.2 #1 combined as bob-cli-12f for the deferred A1 installed visual pass. 121.1 #2 latency portion, .1 #3 and .2 #2 combined as bob-cli-12g for the A3 quiet on/off and pre/post-Peek measurements. This paired workload differs from bob-cli-tq and bob-cli-10r. Mac still ran pre-Peek afc004b1 with one loaded panel-order observation of 368.05 ms and typing p95 114.31 ms (n=15), no valid after verdict. Declined 121.2 #3 because Bryan selected record_frosted_decision=no and .2 #3 already contains the required draft. No competing memory task or edits. 121.1 #4 and 121.2 #4–5 verification evidence reviewed, including the superseded CI failures and remaining device checks.

[2026-12-22T07:24:09Z · bob-cli-121.land--1] LANDING VERIFICATION. Both phases are closed done and committed, with no NO COMMIT notes. Reviewed Mac commits 20b49106, ed34dbaa, 7d2ea54a and 39541229.

SCREENSHOT CORRECTION (note 2): with the frost on, the editor well fills with thick material and the agenda and preview wells with regular. The opaque panel, Reduce Transparency and render fixtures keep regular/thin/thin. The picker, Pull-In, move, inbox route, ref parent and mail close cards now use the shared 0.5 pt outline that strengthens with Increase Contrast, and the snippet picker gained one. The change is in bob-mac-capture on base 5fbaf5fe and is committed by this turn's final declaration. bob-cli has no source changes.

INTEGRATION: audited drift through bob-mac-capture 5fbaf5fe and bob-cli d160f5b69. No new material wells or fixed top-level borders. The remaining fixed 0.08 borders in Capture views are a nested row and a capsule, left alone by plan.

TESTS: macOS CI run 50988998085 is green on the exact tree to be committed (df313740): 6925 tests, 0 failures, 2 skipped, including CapturePanelWellSurfaceTests 8/8, CapturePanelTranslucencyTests 5/5, CapturePanelPeekTests 8/8, CapturePanelEyeLineTests 7/7 and CapturePanelTitleLayoutTests 1/1. The local macos-ci-check watcher itself exited 1: it hit the GitHub API rate limit about 20 minutes before the run finished. The run was not canceled, and its result was read from GitHub afterward. Athena portable-check: 3703 tests, 0 failures, 2 skipped. Mac scratch bundle and all four test-target typechecks passed. bob-cli check passed at f79ac433e.

DOCS: the full docs-check passes. capture-panel.md is 5977 of 6000 words and idle-agenda.md 3196.

SYMBOLS: epic-symbols reports no entries. bob-cli has no symvision recipe.

NOT MEASURED: hotkey-to-panel latency with this change, and how the panel looks on the Mac. CI cannot photograph the blur, and the installed app had logged no panel opens in the sampled 4 hours. Latency stays with bob-cli-12g and the visual pass with bob-cli-12f. Lane cost by code: one environment value and one fill choice per well, and seven borders through a shared modifier. Nothing was added to show, input or sizing.

FOLLOW-UP TRIAGE: 121.1 #1 went to bob-cli-zb and bob-cli-rs, with active owners bob-cli-122 and bob-cli-11y. 121.1 #2 and 121.2 #1 share bob-cli-12f. The latency part of 121.1 #2, 121.1 #3 and 121.2 #2 share bob-cli-12g. Declined 121.2 #3: the reviewer chose no memory record, and the draft is already on that phase. No duplicate tasks were filed.

## Attachments

- 🔒 20261221\_170214.png · image/png · 2880×1740 · 1.62278 MiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-121.1](bob-cli-121.1.md) | Frosted capture panel shell with accessibility fallbacks | ✓ closed | medium | 2026-12-21 | 1 | 3 |
| [bob-cli-121.2](bob-cli-121.2.md) | Hold-Option Peek quasimode | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-121: Capture panel see-through: frost always, Peek on demand [closed]"]
    n1["bob-cli-121.1: Frosted capture panel shell with accessibility fallbacks [closed]"]
    n2["bob-cli-121.2: Hold-Option Peek quasimode [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-121.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.1.md) | [bob-cli-121.1](bob-cli-121.1.md) | 3 |
| [bbugyi200.apollo.bob-cli-121.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.2.md) | [bob-cli-121.2](bob-cli-121.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-121.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-121.land.md) | [bob-cli-121](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@20b4910`](https://github.com/bobs-org/bob-mac-capture/commit/20b491060e7b34feaa0644c1ab014ffc21c58847) | feat(capture): add frosted panel with accessibility fallbacks | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:12:13 EST |
| bob-mac-capture | [`bob-mac-capture@ed34dba`](https://github.com/bobs-org/bob-mac-capture/commit/ed34dbaa543f97ecf1a184576491c48f8eeb938e) | fix(mac): repair capture test target compilation | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 16:48:34 EST |
| bob-mac-capture | [`bob-mac-capture@7d2ea54`](https://github.com/bobs-org/bob-mac-capture/commit/7d2ea54a59940bdf7c267e17e48388451f1c579b) | test(capture): align closed-scope picker empty states | [bob-cli-121.1](bob-cli-121.1.md) | 2026-12-21 17:44:09 EST |
| bob-mac-capture | [`bob-mac-capture@3954122`](https://github.com/bobs-org/bob-mac-capture/commit/39541229a9072f3c8f73c6925feb337e6d0a48aa) | feat(capture): hold Option to peek behind the panel | [bob-cli-121.2](bob-cli-121.2.md) | 2026-12-21 22:12:28 EST |
| bob-mac-capture | [`bob-mac-capture@9b1d49c`](https://github.com/bobs-org/bob-mac-capture/commit/9b1d49c85a0c8a59fb0a59899624743d0ef382fc) | fix(capture): separate the text wells from the frost | [bob-cli-121](README.md) | 2026-12-22 02:27:28 EST |
| bob-cli--plans | [`bob-cli--plans@e7134ee`](https://github.com/bobs-org/bob-cli--plans/commit/e7134ee489d539b27de760040770ee5c7d90cb91) | chore(plans): mark capture\_panel\_see\_through\_1 done | [bob-cli-121](README.md) | 2026-12-22 02:27:56 EST |
