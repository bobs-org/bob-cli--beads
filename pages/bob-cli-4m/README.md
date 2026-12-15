# Bead: bob-cli-4m — Day-long reviewAnsweredKeys path:line keys can name a different row after a line-shifting edit

[Bead Pages](../README.md) / bob-cli-4m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0x9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0x9.md) · **Size:** medium
**Created:** 2026-10-06 09:48:04 EDT · **Closed:** 2026-10-06 10:42:51 EDT

## Description

\## Bug

- **Location:** `reviewAnsweredKeys` in plugins/bob-navigation-hotkeys/src/536-plugin-review-advance.js (read in `continueReviewWalkAfter` / `advanceReviewWalkAfterAnswer`, written by `addReviewAnsweredKeys`)

`reviewAnsweredKeys` stores `path:line` keys for the whole day, so any later line-shifting edit can make a stored key name a different, still-due row, and later advances then treat that row as handled. Examples are hand inserts and a recurring task's completion inserting the next occurrence above it.

Repro: land `]s` on a due row, answer it (any advancing answer) so its `path:line` key enters `reviewAnsweredKeys`, then insert a new due task line above a later due row in the same note so that row inherits the stored key, then answer another row and advance — the shifted row is skipped as already handled.

Impact: the review walk can silently skip due rows for the rest of the day after ordinary line-shifting edits; recovery is `[s` or `<C-o>`, but the skip is silent.

---

\## Bug

- **Location:** `reviewAnsweredKeys in plugins/bob-navigation-hotkeys/src/536-plugin-review-advance.js`

Land ]s, answer to store a path:line key, insert a due line above a later due row so it inherits the key, answer again and advance — the shifted row is skipped as handled.

Later advances silently treat an unreviewed due row as handled for the rest of the day.

## Notes

[2026-10-06T14:42:51Z · 0x9.f0] Fixed by review-walk text identity (nav 2.7.1): position comes only from this gesture's rows, handled keys verify by note+text, neighbours resolve by text refs. Covered by test-navigation-review-advance.cjs walk-identity tests (stale accumulator, lagging row, line-shifting answer, legacy anchors, text-first stamp match, collectReviewAnswerKeys) and test-navigation-review-advance-gestures.cjs (answer-move-answer order, stale-alias park, re-indexed origin).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4m: Day-long reviewAnsweredKeys path:line keys can name a different row after a line-shifting edit [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0e.cdx][1] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][2] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.grk][3] | Need compact status of the ten highest-impact candidates before ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.grk/README.md

<!-- sase:referenced-by:end -->
