# Bead: bob-cli-f9.5 — The roots line in the bob-plan block

[Bead Pages](../README.md) / [bob-cli-f9](README.md) / bob-cli-f9.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.by` · **Assignee:** `bob-cli-f9.5` · **Size:** medium
**Created:** 2026-11-01 12:12:36 EST · **Closed:** 2026-11-01 16:09:51 EST
**Plan:** [202611/retire\_type\_cap\_today\_roots.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/retire_type_cap_today_roots.md)

## Description

plugins-today-roots: add a pure planTodayRoots model, paint the ringed roots line after the ★ type line with click-to-open, styles, and repaint wiring, and run the shared today_roots vectors plus DOM tests, then sync.

## Notes

[2026-11-01T21:08:56Z · bob-cli-f9.5] PROPOSED FOLLOW-UP: Chromium missing for test-command-mode-sheet-sequence-dom.cjs — fails identically on clean master, already tracked by bob-cli-f1

[2026-11-01T21:09:14Z · bob-cli-f9.5] PROPOSED FOLLOW-UP: freshness-namespace reload event empty vs obsidian-tasks-plugin:reload-open-search-results and gcal-events create listener 0!==1 — fail identically on clean master, already tracked by bob-cli-et

[2026-11-01T21:09:25Z · bob-cli-f9.5] PROPOSED FOLLOW-UP: note-ready startup storm 1!==2 and relationIndex layout-ready timeout — fail identically on clean master, already tracked by bob-cli-eh

[2026-11-01T21:09:51Z · bob-cli-f9.5] Painted the bob-plan roots line after ★ with area-hued hollow rings and faint tabular counts. planTodayRoots matches CLI today_roots vectors (copied from b71a6c15); DOM tests cover click, unfiled, aria, placement. npm run build/validate/docs:check pass; targeted today-roots+home-chips+plan-budget 82/82. Full npm test 4780 pass + 5 failures identical on clean master (bob-cli-f1, bob-cli-et, bob-cli-eh). Synced bob-ledger-tools to the vault.

## Dependencies

- **Depends on:** [bob-cli-f9.3](bob-cli-f9.3.md) ✓ · ⧖ 2026-11-01
- **Depends on:** [bob-cli-f9.4](bob-cli-f9.4.md) ✓ · ⧖ 2026-11-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-f9.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-f9.5/README.md) | [bob-cli-f9.5](bob-cli-f9.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1d66ffd`](https://github.com/bobs-org/bob-plugins/commit/1d66ffd67e31728031216b45a52dc0a9a34c7045) | feat(plan): show Today's root parents on the bob-plan block | [bob-cli-f9.5](bob-cli-f9.5.md) | 2026-11-01 16:11:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-f9.5][1] | Need remaining notes, DECISIONS, and close preconditions | 2 |
| read-by | [agent:bob-cli-f9.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-f9.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-f9.land/README.md

<!-- sase:referenced-by:end -->
