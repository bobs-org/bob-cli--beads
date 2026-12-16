# Bead: bob-cli-106.7 — Tags row, key, stage UI, and plugin docs

[Bead Pages](../README.md) / [bob-cli-106](README.md) / bob-cli-106.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.7` · **Size:** medium
**Created:** 2026-12-16 12:30:33 EST · **Closed:** 2026-12-16 15:48:03 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

## Description

tags-stage-ui: Add the Tags card row and header line, the card key, and the stage UI on the Type stage frame. The UI includes state wells, ghost clock state, diff chips, the consequence strip, the line preview, listbox ARIA, and the mobile fallback. Also update task-card docs, then build and sync.

## Notes

[2026-12-16T20:47:49Z · bob-cli-106.7] PROPOSED FOLLOW-UP: Write the authorized decisions-web record "Task Card tags toggle the %o catalog on existing tasks" (plan decision decision_record=yes); no phase owns it, so the land agent should place it

[2026-12-16T20:48:03Z · bob-cli-106.7] Tags row/key/stage UI/docs done and verified. Commit cb4c3d13 (pushed, origin/master has it): Tags row after Type, g key, Tags header pills, 354 stage UI (wells, ghost clock, chips, consequences, preview, ARIA, mobile fallback), task-card docs. Tests: 164 pass across tags-stage-model/tags-commit/tags-stage-ui/card-model/card-view/twin suites + 142 pass in adjacent key/row suites; build:check and docs:check green. Vault sync NOT run: nav-hotkeys vault stamp points at bob-cli_12 uncommitted build bytes no commit reproduces, and a foreign 104.7 monitor is live in WS 12, so -F is prohibited; full sync otherwise clean. Land agent: sync after the stamp clears.

[2026-12-16T20:58:40Z · bob-cli-106.7] Vault deploy update (escalation successor): the -F question was NOT sent to Bryan and -F must not be used. The nav-hotkeys and task-status-cycler vault stamps are bob-cli-104.7's in-flight WS-12 build (e98c393 + uncommitted task_close_fields twin fix); that bead is IN_PROGRESS with its recovery monitor bob-cli-104.7--mon-0 live in WS 12. -F would strip its verified close-field fix from the vault. Clears without -F: deploy.rs permits a same-checkout resync once WS-12 HEAD descends from e98c393, and any clean checkout passes the inclusion proof if a reachable commit holds the stamped bytes. Land agent: after bob-cli-104.7 lands, git fetch, bring a clean checkout to origin/master, run bob plugins sync (no -F). Only if it still refuses (rebase rewrote main.js so no commit holds the stamped bytes) and 104.7's twin delta is confirmed on origin/master, ask Bryan before -F.

## Dependencies

- **Depends on:** [bob-cli-106.3](bob-cli-106.3.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [bob-cli-106.6](bob-cli-106.6.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-106.8](bob-cli-106.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.7.md) | [bob-cli-106.7](bob-cli-106.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@cb4c3d1`](https://github.com/bobs-org/bob-plugins/commit/cb4c3d134f92dc5073da15c8f651e46beef61035) | feat(navigation): add Task Card Tags row, key, stage UI, and docs | [bob-cli-106.7](bob-cli-106.7.md) | 2026-12-16 15:45:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.7][1] | Need full phase details and notes | 3 |
| read-by | [agent:bob-cli-106.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.7.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
