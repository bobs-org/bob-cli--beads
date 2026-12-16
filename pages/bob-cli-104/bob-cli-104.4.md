# Bead: bob-cli-104.4 — Fix the cancel prune list-marker bug and make direct cancel keep notes

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.4` · **Size:** medium
**Created:** 2026-12-16 09:14:41 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

cancel-keeps-notes: stop remove_token_and_normalize_gap from trimming into the list marker (bob-cli-xb) and, per direct_cancel_notes, give prune_daily's cancel callers the reconcile keep-notes rule (bob-cli-xa), syncing the cancel vectors to bob-plugins.

## Notes

[2026-12-16T16:25:16Z · bob-cli-104.4] PROPOSED FOLLOW-UP: Decide whether deferred Pomodoro-link cleanup should preserve authored child notes; direct cancellation preserves them while deferral pruning remains unchanged by this phase decision.

## Dependencies

- **Depends on:** [bob-cli-104.3](bob-cli-104.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-104.5](bob-cli-104.5.md) ◐ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.4.md) | [bob-cli-104.4](bob-cli-104.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ba1d325`](https://github.com/bobs-org/bob-cli/commit/ba1d325f504beb2bc6c9a6a824ba1c42b3054986) | fix(task-cancel): preserve notes and list markers | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:44:33 EST |
| bob-plugins | [`bob-plugins@debfa1a`](https://github.com/bobs-org/bob-plugins/commit/debfa1a2887336782df6232d2c173250beb5557c) | fix(pomodoro): preserve cancel notes | [bob-cli-104.4](bob-cli-104.4.md) | 2026-12-16 11:45:07 EST |
