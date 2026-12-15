# Bead: bob-cli-94 — Review-walk settle reads the answered task's after-line at its pre-write index, which a BLOCKS insertion above shifts

[Bead Pages](../README.md) / bob-cli-94

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.8u` · **Size:** medium
**Created:** 2026-10-18 08:05:49 EDT · **Closed:** 2026-10-24 12:10:25 EDT

## Description

Found while fixing the Ctrl+Shift+B cursor/viewport jump (bob-navigation-hotkeys 2.45.2). Repo: bob-plugins (linked).

`BulletPropertyPickerModal.settleReviewOrigin` (`plugins/bob-navigation-hotkeys/src/350-picker-task-card.js`) reads the after-line with `getEditorLine(this.editor, this.reviewLineIndex)` — the line index captured before the write. A same-note write can shift the reviewed task: when a same-note prerequisite above the reviewed task gains a generated `🧱 BLOCKS:` line, the reviewed task moves down one line, so `reviewLineIndex` now points at the BLOCKS line (or, after a prerequisite removal that deletes a BLOCKS line above, at the line above). `continueReviewWalkAfter` then receives the wrong `afterLine` and may misjudge whether the answered row left today's walk (`decisions:answering-advances-the-walk`).

Root cause: the after-line is looked up at a pre-write index instead of the planner's post-write line (`plan.parentLineNext`, or a mapping through the committed line alignment). Fix direction: have the writers hand the settle step the dependent's post-write line (or map `reviewLineIndex` through the same alignment `applyEditorContentTransaction` now computes), and add a review-walk test where a same-note prerequisite above the reviewed task gains a BLOCKS line.

---

\## Bug

- **Location:** `plugins/bob-navigation-hotkeys/src/350-picker-task-card.js: BulletPropertyPickerModal.settleReviewOrigin (reviewLineIndex)`

Open a note with a same-note prerequisite directly above a task; land the review walk (]s) on that task; Ctrl+Shift+B, pick the prerequisite above (BLOCKS mirror is on by default). The dependent moves down one line, but settleReviewOrigin reads getEditorLine(editor, reviewLineIndex) at the old index, which is now the generated BLOCKS line.

The walk may misjudge whether the answered row left the walk, so it can advance or stay incorrectly after a same-note Depends-On commit from a review landing.

## Notes

[2026-10-24T14:16:50Z · bob-cli-an.6.6.6.5.6.2] Evidence for blocks-shift fix: review settle now aligns reviewOriginContent to current content via alignEditorLines and reads reviewed task at matched new line (not pre-write index). Covered by review-advance-gestures tests (BLOCKS insert advances once to next, deletion stays, idempotent, no BLOCKS/cursor substitution). Plugin 2.56.3 deployed and synced; leaving open for parent lander.

[2026-10-24T16:10:25Z · bob-cli-an.6.6.6.5.6.land--1] Verified in batch-6 landing: read phase .2 and every note, commits 42f86c8/3a7368a and source. Review origin follows transaction line mapping through a same-note BLOCKS insertion, using the post-write task line for settle; focused regression passes. Integrated plugin focused tests 91/91, full npm test 3560/3560 and manifest validation 7/7; phase records deployment. Later plugin changes do not invalidate this path. Canonical CLI check failures are unrelated active bd/bc owners, recorded on the epic.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-94: Review-walk settle reads the answered task's after-line at its pre-write index, which a BLOCKS insertion above shifts [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.land][1] | Batch 6 successor planning by bob-cli-an.6.6.6.5 lander: rank candidate | 1 |
| read-by | [agent:bob-cli-an.6.land][2] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
