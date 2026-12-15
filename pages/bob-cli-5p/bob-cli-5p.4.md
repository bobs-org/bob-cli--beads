# Bead: bob-cli-5p.4 — Install, deploy, vault closeout text, memory, and live check

[Bead Pages](../README.md) / [bob-cli-5p](README.md) / bob-cli-5p.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0yb](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.0yb.md) · **Assignee:** `bob-cli-5p.4` · **Size:** small
**Created:** 2026-10-08 11:03:15 EDT · **Closed:** 2026-10-08 12:05:12 EDT
**Plan:** [202610/recurring\_review\_tier.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/recurring_review_tier.md)

## Description

rollout: install bob, sync plugins, verify the live vault's overdue recurring rows walk in RECURRING, adjust the Morning review text, apply or defer the memory changes, and leave Bryan a checklist.

## Notes

[2026-10-08T16:05:02Z · bob-cli-5p.4] PROPOSED FOLLOW-UP: memory_records=no per epic DECISIONS — add decisions/recurring-occurrences-walk-when-due record, mark decisions/review-walk-is-tiered superseded-in-part, update glossary/task-freshness tier order; review-walk-is-tiered still claims recurring tasks are in no tier, contradicting schema 11 code

[2026-10-08T16:05:12Z · bob-cli-5p.4] Rollout verified: just install (schema 11); live vault shows the 4 census overdue rows in RECURRING with exact due_on/overdue (25/13/8/7d), counts.due/new/rotten unchanged at 1/1/0, no recurring_undated warnings; #gtd rows still walk as pre/post (checklist wins, verified with BOB_NOW=2026-10-09); plugins synced, deployed main.js identical to repo (ledger 1.36.0, nav 2.13.0); Morning review line edited in place and vault-sync pushed (local==remote 3f57b2dc); memory deferred per DECISIONS as PROPOSED FOLLOW-UP; just check green

## Dependencies

- **Depends on:** [bob-cli-5p.1](bob-cli-5p.1.md) ✓ · ⧖ 2026-10-08
- **Depends on:** [bob-cli-5p.2](bob-cli-5p.2.md) ✓ · ⧖ 2026-10-08
- **Depends on:** [bob-cli-5p.3](bob-cli-5p.3.md) ✓ · ⧖ 2026-10-08
