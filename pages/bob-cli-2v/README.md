# Bead: bob-cli-2v — \`:\` Task Link Picker for bob capture and Bob Mac Capture

[Bead Pages](../README.md) / bob-cli-2v

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3j` · **Assignee:** `bob-cli-2v.land`
**Created:** 2026-09-30 13:00:14 EDT · **Closed:** 2026-09-30 16:14:12 EDT
**Plan:** [202609/task\_link\_picker.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202609/task_link_picker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/task_link_picker.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202609/task_link_picker.md

<!-- sase:links:end -->

## Description

Typing `:` at the start of any capture item, including any item of a blank-line-separated batch draft, opens a fast, beautiful fuzzy picker over every open (not done or canceled) task in the vault's area and project notes. Accepting a task replaces the `:` query with the canonical `@route:block-id` link. Tasks without a block ID get one first, from a prefilled suggestion. The link can then be captured as-is or started with `=`, so any task can be linked into today's Pomodoros in a few keystrokes.

## Notes

[2026-09-30T18:33:59Z · bryanbugyi34@gmail.com] This doesn't seem to work. See 🔒 20260930\_143313.png for context. The epic lander agent should try to fix this.

[2026-09-30T18:44:39Z · bob-cli-2v.land] LAND TRIAGE (bob-cli-2v.land): PROPOSED FOLLOW-UP outcomes. (1) pomodoro_name.rs:808 '|| true' clippy deny (bob-cli-2v.1 #1, .2 #1, .4 #1): not caused by this epic (from bob-cli-28.1, commit 22abed4); reproduced on master f7d9c58 and corroborated as a DISCOVERED ISSUE note on active epic bob-cli-28, whose closeout owns it; bob-cli-v tracks warnings only. No new task. (2) CLT-only mac host lacks XCTest so 'just test' cannot run (bob-cli-2v.3 #2, .5 #1): the environmental root cause (no local Swift test gate; agents must watch bob-mac-capture Actions to green) duplicates bob-cli-1x, so a +1 with bob-cli-2v evidence was recorded there. The part asking to run TaskLinkPickerPresentationTests / CaptureTaskLinkPanelTests on CI is epic work, not a follow-up. (3) 'needs one green macOS 26 SwiftPM CI run' (bob-cli-2v.5 #2): declined as a task because the epic caused it. It is remaining epic work: CI run 36758703183 on e9865e6 is RED at Test with a test-target compile error (TaskLinkPickerPresentationTests.swift:488/494 call pullForwardLine on CapturePickerPresentation; it lives on TaskLinkPickerIndex), so no new Swift test has ever run. The landing tale plans that fix.

[2026-09-30T18:46:49Z · bob-cli-2v.land] LAND AUDIT (bob-cli-2v.land, before landing tale): read all five closed phase beads and their notes, the plan, bob-cli commits 5ef8eb7/d67bbb0/b672114, and bob-mac-capture e9865e6 (it carries both mac_core and mac_panel). bob-cli is complete: the claim predicate is shared by execution, editor, and completion; T1/T2, discovery, groups, order, ranker, and the task_link candidate contract match the plan. On master f7d9c58: cargo fmt clean, cargo test green (1334 lib + 650 cli), and clippy's only error is the pre-existing pomodoro_name.rs:808. Remaining epic work: (a) bob-mac-capture CI run 36758703183 is RED (TaskLinkPickerPresentationTests.swift:488/494 compile error), so no new Swift test has run; (b) mac_panel gaps: removePickerTrigger's fallback deletes the range without a ':' check; the link-mode cancelTaskIDPrompt ignores clearCompletion and restores a stale picker; the ID-less splice uses the request route instead of success.route; acceptPickerRowAndStart returns silently on a stale draft; an extra capture-complete runs on every open; 'No active tasks match' wording; missing locator/prompt colors; README keyboard tables not updated and no Task Link Picker subsection; most plan step-9 panel tests and fake-bob cases missing; three fixtures unreferenced; (c) bob-cli leftovers: the completion_field_at doc comment is misplaced above task_link_completion_field_at, and find_single_future_scheduled_field is needlessly pub(crate). Integration: f7d9c58 (bob-cli-2w.4 cancel docs) needs no change; no other bob-mac-capture commit landed after the epic started. No --epic-symbol entries; no parent bead. Proposing landing tale sase_plan_task_link_picker_landing.md, which ends with the epic closeout.

[2026-09-30T20:14:12Z · 3k] Closeout for epic bob-cli-2v (`:` Task Link Picker).

THE BUG AND ITS FIX: Bryan installed bob-cli f7d9c58 + bob-mac-capture e9865e6 and typed `:`: the panel showed "Pick any open task — press Tab to browse" but the picker card never opened. Root cause: a stdout pipe deadlock in BobProcessClient.run — it read stdout/stderr only inside process.terminationHandler, after exit. A pipe holds 64 KiB; capture-complete for `:` returns ~592 candidates / ~246 KB, so bob blocked in write(2), never exited, and the call hung until the 20s defaultTimeout threw timedOut. Fix (bob-mac-capture 8b40e08): drain both pipes concurrently on background readers from launch (DispatchGroup entered before launch), resume only after exit + both EOFs, timeout covering the whole span. Real-vault harness on mac (final run): `:` -> task_link 591 candidates in 0.031s, index 55 sections in 0.043s, filters 6-26ms; `:gtd` -> 166 rows in 0.023s; `Buy milk\n\n:` cursor 11 -> 591 rows in 0.025s. No timedOut.

COMMITS: bob-cli 5ef8eb7, d67bbb0, b672114, 8f2a02e (no bob-cli code change needed in this tale). bob-mac-capture e9865e6, 6191dec, plus this tale: 8b40e08 (concurrent drain + vault-sized regression tests + chip-refetch fix + Text deprecation cleanup), e7cb242 (15 panel tests + 6 real-bob fixtures), 9de8eb9 (:dee partial-presentation correction).

RESULTS: macOS 26 SwiftPM run 36770569427 fully green (Lint, Build, Test, Bundle, Verify plist/signature, Launch smoke, Install/reinstall). Chip-refetch fix: openPickerFromChip presents from chip candidates on bare `:` (cursor == r.start+1), refetching only when a query was typed. Tests: 1MiB/256KiB drain test, 600-row decode test, 600-row end-to-end picker test, batch open at {10,11}, selection chip, filter keystrokes run no subprocess, single completion for bare `:`, fast-typed `:dee` partial-after-refetch, Return/= /Shift-Return/Command-Return submit (recorded capture argv asserted), Backspace empties, two-stage Escape, ID-less prefill/splice/=/submit/duplicate-error. Fixtures (all real-bob output on the worked-example vault, BOB_NOW 2026-09-30 09:02:00, sanity-checked identical to task-link-complete-full.json): task-link-parse-buymilk, task-link-complete-buymilk, task-link-task-id-success, task-link-task-id-duplicate (exit 1), task-link-capture-deep-fix, task-link-capture-fix-flaky-gkeep. Text+Text deprecation warnings gone (mac build prints none from either file). One red CI along the way (36770217719): my :dee test wrongly mirrored the `^` full-snapshot flow; real bob answers `:dee` with {0,4} so the {0,1} refetch can't match — corrected the test to the actual partial presentation in 9de8eb9, then green.

FOLLOW-UPS (already triaged, do not refile): clippy pomodoro_name.rs:808 `|| true` belongs to bob-cli-28; XCTest-less mac host is a +1 on bob-cli-1x.

## Attachments

- 🔒 20260930\_143313.png · image/png · 2872×1656 · 732.331 KiB (private attachment)

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-2v.1](bob-cli-2v.1.md) | Vault-wide linkable-task discovery and fuzzy ranking | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [bob-cli-2v.2](bob-cli-2v.2.md) | \`:\` picker-query grammar in capture, capture-parse, and completion fields | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [bob-cli-2v.3](bob-cli-2v.3.md) | CaptureCore task-link picker index, source, and decoding | ✓ closed | medium | 2026-09-30 | 0 | 0 |
| [bob-cli-2v.4](bob-cli-2v.4.md) | \`task\_link\` completion candidates, round-trip tests, and docs | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [bob-cli-2v.5](bob-cli-2v.5.md) | Bob Mac Capture task-link picker panel, ID prompt, and keys | ✓ closed | medium | 2026-09-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-2v: `:` Task Link Picker for bob capture and Bob Mac Capture [closed]"]
    n1["bob-cli-2v.1: Vault-wide linkable-task discovery and fuzzy ranking [closed]"]
    n2["bob-cli-2v.2: `:` picker-query grammar in capture, capture-parse, and completion fields [closed]"]
    n3["bob-cli-2v.3: CaptureCore task-link picker index, source, and decoding [closed]"]
    n4["bob-cli-2v.4: `task_link` completion candidates, round-trip tests, and docs [closed]"]
    n5["bob-cli-2v.5: Bob Mac Capture task-link picker panel, ID prompt, and keys [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-2v.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2v.1/README.md) | [bob-cli-2v.1](bob-cli-2v.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-2v.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2v.2/README.md) | [bob-cli-2v.2](bob-cli-2v.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-2v.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2v.4/README.md) | [bob-cli-2v.4](bob-cli-2v.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-2v.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-2v.5/README.md) | [bob-cli-2v.5](bob-cli-2v.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-2v.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-2v.land.md) | [bob-cli-2v](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`5ef8eb7`](https://github.com/bobs-org/bob-cli/commit/5ef8eb724c44a1964c2d0a0c473587bea540fe41) | feat(capture): add task-link picker query grammar for colon items | [bob-cli-2v.2](bob-cli-2v.2.md) | 2026-09-30 13:18:07 EDT |
| bob-cli | [`d67bbb0`](https://github.com/bobs-org/bob-cli/commit/d67bbb0e174f128225424f5ab9a92c2fc09fa612) | feat(capture): add read-only linkable-task discover scanner with tiered ranker | [bob-cli-2v.1](bob-cli-2v.1.md) | 2026-09-30 13:27:40 EDT |
| bob-cli | [`b672114`](https://github.com/bobs-org/bob-cli/commit/b672114fa48247484ff4c0da0788f7a27f609d39) | feat(capture): complete task\_link picker candidates, round trips, and docs | [bob-cli-2v.4](bob-cli-2v.4.md) | 2026-09-30 14:02:04 EDT |
| bob-mac-capture | [`bob-mac-capture@e9865e6`](https://github.com/bobs-org/bob-mac-capture/commit/e9865e69018583d46a84f951d7b212b7a9d499f3) | feat(capture): task-link picker panel, ID prompt, and keys | [bob-cli-2v.5](bob-cli-2v.5.md) | 2026-09-30 14:27:22 EDT |
| bob-cli | [`8f2a02e`](https://github.com/bobs-org/bob-cli/commit/8f2a02ec31d23d3b70bde8a4dcd7fc751dcc0461) | refactor(capture): move completion doc comment and privatize schedule helper | [bob-cli-2v](README.md) | 2026-09-30 15:14:00 EDT |
| bob-mac-capture | [`bob-mac-capture@6191dec`](https://github.com/bobs-org/bob-mac-capture/commit/6191dec5428e2e037492175b930415bdaa0dd0ac) | fix(capture): land task-link picker CI fix, gaps, tests, and docs | [bob-cli-2v](README.md) | 2026-09-30 15:14:27 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-2v.5][1] | Need epic status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-2v.5/README.md

<!-- sase:referenced-by:end -->
