# Bead: bob-cli-s9.15.1.2 — Bound daily-note and mail decoration work

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.2` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 19:12:54 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

daily-context: migrate calendar, Pomodoro theme/home, ledger type, mail receipt, Gmail hint, and no-reply renderers to cached context and incremental visible decorations.

## Notes

[2026-12-02T00:12:39Z · bob-cli-s9.15.1.2] PROPOSED FOLLOW-UP: inventory assigns 291h-plugin-snooze-woken-pills.js (Daily-context) and 291e-plugin-event-link-times.js (Daily-context/link-marks) but the daily-context file list omits both; land agent should confirm they land in task-marks/link-marks and get expanded-workload coverage

[2026-12-02T00:12:54Z · bob-cli-s9.15.1.2] Migrated all 7 daily-context renderers (gcal 291, theme 279, home 273, ledger-type 268, mail 271e, gmail-hint 271i, no-reply 264b) to shared doc facts + incremental visible decorations via new 015b-daily-context-incremental.js driver; per-doc scan/model/section/link caches; selection-independent marks skip cursor-only updates; gmail hint viewport-independent with old/new cursor rows. Verified: new 6-test parity suite green, 320 unit tests green, editor CPU gate 6/6 (typing best 12.52ms, cursor best 10.88ms vs 14ms budgets), validate 12/12, docs:check green, inventory rows updated, vault synced on merged origin/master (sibling task-marks phase landed concurrently; conflicts in package.json + inventory resolved). Follow-up recorded for 291h/291e ownership.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.2/README.md) | [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@4a257f6`](https://github.com/bobs-org/bob-plugins/commit/4a257f629254fd026e768f8d18f15cdad55c3fb0) | feat(ledger-tools): incremental daily-context driver for seven renderers | [bob-cli-s9.15.1.2](bob-cli-s9.15.1.2.md) | 2026-12-01 19:13:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.2][1] | Need full bead fields including notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.2/README.md

<!-- sase:referenced-by:end -->
