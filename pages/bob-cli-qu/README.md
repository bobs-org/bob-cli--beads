# Bead: bob-cli-qu — Snooze feature broke two unit tests: relation-links-stage order and prose-field-roles modal lint

[Bead Pages](../README.md) / bob-cli-qu

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1gw--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1gw.md) · **Size:** small
**Created:** 2026-11-27 06:50:23 EST · **Closed:** 2026-11-27 07:02:04 EST

## Description

\## CI failure

Two deterministic unit failures from the recently landed Alt+Z Snooze Card feature (ad38b38a), untouched by the embedded-catalog-cards change.

1. `scripts/test-navigation-relation-links-stage.cjs` — "links-to row follows blocks with N, first label, cut target, and +K": expects link-row order `['schedule', 'depends-on', 'blocks', 'links-to', ...]` but the code now emits `'snooze'` second. The test was last touched before the snooze feature landed.
2. `scripts/test-prose-field-roles.cjs` — asserts `plugins/bob-navigation-hotkeys/src/744-snooze-card-modal.js` text control has a `bob-text` role within the previous 3 lines; the new modal does not satisfy the prose roles lint.

Remediation: update both tests (and/or the modal) for the snooze row and modal roles. Verify with `node --test scripts/test-navigation-relation-links-stage.cjs` and `node scripts/test-prose-field-roles.cjs`.

---

\## CI failure

- **Node:** `scripts/test-navigation-relation-links-stage.cjs::links-to row follows blocks; scripts/test-prose-field-roles.cjs`

Embedded catalog cards implementation, workspace bob-cli_15. Both failures reproduce deterministically in isolation on the final tree (post-merge c41e07e9): the relation-links assertion diff is a static expectation mismatch (expected list lacks 'snooze'), and the prose lint is a static source-roles check on 744-snooze-card-modal.js. Neither file is touched by the embedded-catalog-cards change (git diff shows no overlap), and both failures name the recently landed Alt+Z Snooze Card feature (ad38b38a). Deterministic, not load-related.

## Notes

[2026-11-27T12:02:04Z · bob-cli-q5.6.1.land] Caused by epic bob-cli-q5.6.1 (Snooze Card) and fixed in its landing commit in bob-plugins: test-navigation-relation-links-stage.cjs now expects the planned 'snooze' row after 'schedule'; 744-snooze-card-modal.js declares '// bob-text: literal snooze time' above the time input. The landing also fixed a third epic-caused failure (test-navigation-task-card-view.cjs 'q closes from a focused More row' asserted z was inert; z is now the Snooze row) and added a Task Card z dispatch/repeat-guard unit test. Verified: node --test on both nodes plus task-card view/model and snooze-card suites, 241/241 pass on bob-plugins c6fbeb36 + landing edits.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qu: Snooze feature broke two unit tests: relation-links-stage order and prose-field-roles modal lint [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mm--code][1] | Need the candidate report before filing or corroborating | 1 |
| read-by | [agent:bob-cli-q5.6.1.land][2] | Possible duplicate of the two snooze-caused test failures fixed in this landing | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1mm.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-q5.6.1.land.md

<!-- sase:referenced-by:end -->
