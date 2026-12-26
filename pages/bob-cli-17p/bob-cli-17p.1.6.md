# Bead: bob-cli-17p.1.6 — Deploy to the Mac and check the build

[Bead Pages](../README.md) / [bob-cli-17p.1](bob-cli-17p.1.md) / bob-cli-17p.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-17p.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-17p.plan.md) · **Assignee:** `bob-cli-17p.1.6` · **Size:** small
**Created:** 2026-12-26 08:05:02 EST · **Closed:** 2026-12-26 13:14:55 EST
**Plan:** [202612/review\_walk\_landing\_speed\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/review_walk_landing_speed_1.md)

## Description

mac-rollout: deploy the landed plugins to the Mac and confirm they match. It only runs commands and records results, so it makes no commit.

## Notes

[2026-12-26T18:14:55Z · bob-cli-17p.1.6] DEPLOYED to the Mac (Kellys-MacBook-Pro) on 2026-12-26 at 13:14 EST with `bob plugins sync`, no -F. The Mac's bob-plugins checkout pulled forward from 7201bcfd to 491bbb1b, clean and level with origin/master. Two files changed: main.js and manifest.json of bob-navigation-hotkeys. bob-ledger-tools was already current.

Deployed main.js compared with the landed commit 491bbb1b (SHA-256):

| Plugin | Version | Deployed main.js | Match |
| --- | --- | --- | --- |
| bob-ledger-tools | 1.222.0 | 939650e884dd906ad743042874ea8b522358fd35604cf119c86eb43e2f429849 | yes |
| bob-navigation-hotkeys | 2.138.0 | e5bbd073631bdeb7671354cca6be157fd4b41a046bec3aa485adf7bdd40baf76 | yes |

manifest.json and styles.css match for both plugins too.

RESTART STILL NEEDED, but only for the landing timer. Obsidian has been open since 12:54:40 EST, and a read-only `obsidian eval` shows it running bob-ledger-tools 1.222.0 and bob-navigation-hotkeys 2.137.1. Those versions already include the work of phases 1 to 4: the refresh hold (landingHold v1 is live), quiet reports, quiet bank data, and visible-tab repaints. What is missing is reviewWalk API v4: the session has v3 and no `reviewWalk.timings()`. It appears after the next restart.

Obsidian was not restarted, no tabs were switched, and no rows were answered. Landing speed on the Mac has not been measured.

## Dependencies

- **Depends on:** [bob-cli-17p.1.5](bob-cli-17p.1.5.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-17p.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-17p.1.6/README.md) | [bob-cli-17p.1.6](bob-cli-17p.1.6.md) | 0 |
