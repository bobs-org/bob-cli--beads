# Bead: bob-cli-m — First-class authored sub-bullets in Bob capture

[Bead Pages](../README.md) / bob-cli-m

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.00w.f0.f0.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.00w.f0.f0.w0.md) · **Assignee:** `bob-cli-m.land`
**Created:** 2026-08-14 10:54:44 EDT · **Closed:** 2026-08-14 12:35:58 EDT
**Plan:** [202608/capture\_authored\_sub\_bullets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_authored_sub_bullets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/capture_authored_sub_bullets.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202608/capture_authored_sub_bullets.md

<!-- sase:links:end -->

## Description

Bob capture accepts a one-line parent followed by flat authored bullets, applies capture-wide markers from the end of any input line, writes the children with native Obsidian indentation, and gives the macOS capture app polished bullet editing and exact hierarchical preview behavior.

## Notes

[2026-08-14T16:16:14Z · bob-cli-m.land] LANDING AUDIT: Verified bob-cli-m.1 commit 2d6b0afe and bob-cli-m.2 commit 727b05d0 against their notes, source, tests, and post-start integration. Bob CLI is clean and passes cargo test capture_language (77), authored-bullet plus later wikilink/clip-contract tests, just all (538 unit, 308 CLI, 27 Dataview, 31 Tasks, 1 real-vault), just install-smoke, and git diff --check. Epic remains open because bob-mac-capture PreviewPane omits decoded clip.lines and scheduleLog.lines from explicit Preview, and Shift-Backspace is incorrectly intercepted despite the plain-Backspace-only contract; native edit paths also need the original executable behavior coverage. macOS CI run 31817794155 built the app but failed compiling an unrelated pre-epic autosizing test; /sase_new_task attached that evidence to active epic bob-cli-n. PROPOSED FOLLOW-UP outcomes: bob-cli-m.1 flake -> ready task bob-cli-o; bob-cli-m.2 missing full-block preview -> retained as bob-cli-m remediation work.

[2026-08-14T16:35:58Z · bob-cli-m.land] LANDED. Verified both phases against their notes, the source, and real behavior. bob-cli-m.1 (commit 2d6b0af): capture_language.rs splits TEXT into physical lines, capture.rs renders authored children at the target's dominant indent, and assemble_capture_block orders parent -> authored children -> clip children -> schedule log. Confirmed end-to-end against temp vaults with a freshly built binary, not just from tests: a three-line draft whose child line carries '@work p:1' routed the whole capture, stripped both markers from the child text, and wrote the parent plus two-space-indented children and the schedule log in the documented order; --task-ref nesting put authored children one level under the captured sub-bullet; cross-line duplicate @route and non-bullet continuation prose both failed with precise diagnostics and no write. cargo test capture is green (221 unit + 126 CLI) and the bob-cli tree is clean at 7fa0658. bob-cli-m.2 (commit 727b05d) delivered Ctrl-J/Backspace and sub_bullets decoding but left three gaps, all fixed here in bob-mac-capture commit 3d99000: explicit Preview omitted clip.lines and schedule_log.lines (added CaptureCommandSuccess.previewBlockLines in CaptureCore, rendered by PreviewPane, so preview mirrors Bob's full block; live preview's --no-clip guarantee is unchanged); the router claimed Shift-Backspace despite the plain-Backspace-only contract (all modified Backspace now falls through to AppKit, and the test that asserted the wrong behavior was corrected); and the native edit paths had no coverage beyond their range helper (split into insertBulletNewlineInEditableTextView/deleteEmptyBulletRowInEditableTextView and covered for selection replacement, caret placement, first/middle/final placeholder rows, and pass-through for nonempty rows, ranged selections, noneditable views, and unrelated responders). All 11 new/changed tests pass on real macOS 26 CI (run 31819844188), which closes bob-cli-m.2's largest gap: its AppKit code was previously only reasoned about, never compiled or executed. CaptureCore also verified locally (70 tests, 3 failures identical to unmodified origin/master's 67-test baseline). INTEGRATION: post-start commits d5eaf97 (bob-cli-n.1 wikilink protocol) and 7fa0658 (clip.entries) already consume the line-aware model correctly — the wikilink scanner is line-based and capture-complete defers to capture_language::completion_field_at for line-scoped marker completion; in bob-mac-capture this work rebased onto 60ac163, 2d98f19 and 1d859d9, and the CaptureModelTests conflict with 60ac163 was resolved keeping both sides. FOLLOW-UP OUTCOMES: bob-cli-m.1's nightly shared-sync 'Text file busy' flake -> ready task bob-cli-o (filed by the prior land pass; not re-filed). bob-cli-m.2's missing clip/schedule-log preview -> fixed here rather than deferred, since the epic's own plan requires it. macOS CI is still red on master from four failures that all reproduce without this epic's changes (two pre-epic autosizing metrics, one AttributedString caret defect from bob-cli-n.2 that also reproduces on Linux, and one varying completion case) -> recorded as a DISCOVERED ISSUE on active epic bob-cli-n rather than a new task, because it blocks bob-cli-n.3's release gate and is caused by that epic's work. NOT VERIFIED: the plan's on-Mac manual pass (visual nesting, light/dark, VoiceOver, Dynamic Type, live hotkey behavior) still needs a human at a Mac; task bob-cli-k covers that owner-assisted gate.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-m.1](bob-cli-m.1.md) | Line-aware capture grammar and Markdown output | ✓ closed | medium | 2026-08-14 | 1 | 1 |
| [bob-cli-m.2](bob-cli-m.2.md) | Native bullet editing and hierarchical preview | ✓ closed | medium | 2026-08-14 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-m: First-class authored sub-bullets in Bob capture [closed]"]
    n1["bob-cli-m.1: Line-aware capture grammar and Markdown output [closed]"]
    n2["bob-cli-m.2: Native bullet editing and hierarchical preview [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-m.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-m.1/README.md) | [bob-cli-m.1](bob-cli-m.1.md) | 1 |
| [bbugyi200.athena.bob-cli-m.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-m.2/README.md) | [bob-cli-m.2](bob-cli-m.2.md) | 1 |
| [bbugyi200.athena.bob-cli-m.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-m.land/README.md) | [bob-cli-m](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2d6b0af`](https://github.com/bobs-org/bob-cli/commit/2d6b0afe9053ce9ce6ccc6ccb08f73d7948286d0) | feat(capture): make capture text physical-line-aware | [bob-cli-m.1](bob-cli-m.1.md) | 2026-08-14 11:29:18 EDT |
| bob-mac-capture | [`bob-mac-capture@727b05d`](https://github.com/bobs-org/bob-mac-capture/commit/727b05d0be377490fd27b47d29a72613e449f4f9) | feat(capture): native bullet editing and hierarchical preview | [bob-cli-m.2](bob-cli-m.2.md) | 2026-08-14 12:05:40 EDT |
| bob-mac-capture | [`bob-mac-capture@3d99000`](https://github.com/bobs-org/bob-mac-capture/commit/3d99000a664d9ac091803d16641f2fc380732f6c) | fix(capture): mirror the full capture block in preview | [bob-cli-m](README.md) | 2026-08-14 12:32:45 EDT |
