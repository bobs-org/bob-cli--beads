# Bead: bob-cli-5p.3 — Navigation Hotkeys tier handling and recurring answers

[Bead Pages](../README.md) / [bob-cli-5p](README.md) / bob-cli-5p.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0yb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0yb.md) · **Assignee:** `bob-cli-5p.3` · **Size:** medium
**Created:** 2026-10-08 11:03:15 EDT · **Closed:** 2026-10-08 11:53:32 EDT
**Plan:** [202610/recurring\_review\_tier.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/recurring_review_tier.md)

## Description

nav: teach bob-navigation-hotkeys the recurring tier (labels, commitment set, notices), the Alt+F / Ctrl+Alt+F recurring answer, and which gestures resolve a recurring landing, with tests.

## Notes

[2026-10-08T15:53:09Z · bob-cli-5p.3] PROPOSED FOLLOW-UP: memory_records=no skipped the new decisions/recurring-occurrences-walk-when-due record plus the review-walk-is-tiered superseded-in-part mark and glossary/task-freshness tier-order edit — decisions/review-walk-is-tiered still claims recurring tasks are in no tier and glossary/task-freshness still lists nine tiers, both now contradicting schema 11 / namespace v9 code

[2026-10-08T15:53:13Z · bob-cli-5p.3] PROPOSED FOLLOW-UP: test-navigation-roll-decay.cjs picker-single P2-roll cases expect [?] but get [ ] — reproduces identically on the clean base tree, unrelated to the RECURRING nav work

[2026-10-08T15:53:32Z · bob-cli-5p.3] nav handles RECURRING: machine tier + commitment set + v9 capability gate + fallback jump notices + Alt+F/Ctrl+Alt+F refuse-and-stay with the recurring-tier notice + resolve rules (complete/link-today/card-close-reschedule-dependsOn resolve; lane/route/fresh never). Tests: 5 new in test-navigation-freshness.cjs, resolves predicate + recurrence-insert advance in test-navigation-review-advance.cjs; focused 156/156 pass, npm run validate 6/6, full npm test 2231/2233 with 2 roll-decay failures reproducing on clean base (recorded as follow-up). Nav 2.14.0 committed (515e2e0) and deployed via bob plugins sync --repo (main.js + manifest cmp clean). Memory record skipped per memory_records=no (recorded as follow-up).

## Dependencies

- **Depends on:** [bob-cli-5p.2](bob-cli-5p.2.md) ✓ · ⧖ 2026-10-08
- **Blocks:** [bob-cli-5p.4](bob-cli-5p.4.md) ✓ · ⧖ 2026-10-08
