# Bead: bob-cli-133.1.3 — Redesign and verify the Obsidian recipe menu

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.3` · **Size:** medium
**Created:** 2026-12-22 12:06:52 EST · **Closed:** 2026-12-22 13:28:29 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

obsidian-menu: In bob-plugins, style and bound the list, pin help and hints, and verify real editor typing, key routing and light and dark rendering. Diagnose the existing real Obsidian startup timeout first.

## Notes

[2026-12-22T18:28:06Z · bob-cli-133.1.3] PROPOSED FOLLOW-UP: Keep every real-Obsidian runner in bob-plugins off the desktop bus — 85 scripts that launch Obsidian still inherit DBUS_SESSION_BUS_ADDRESS, so a stuck keyring or portal can freeze them at startup. obsidian-sase-e2e.cjs now sets it to disabled: and stops its whole process group through scripts/e2e-process-group.cjs, which the others could share.

[2026-12-22T18:28:11Z · bob-cli-133.1.3] PROPOSED FOLLOW-UP: gnome-keyring-daemon on athena runs out of file descriptors — its journal logs 'Too many open files' in bursts through 2026-12-22 (soft limit 1024), including 11:38:09, the second the planning run launched Obsidian.

[2026-12-22T18:28:17Z · bob-cli-133.1.3] PROPOSED FOLLOW-UP: The 50 ms 'api.taskLinks session open' perf test in bob-plugins can fail under load — 51.3 ms once in a full test:perf run at load 24, then 16 to 23 ms in 4 of 4 runs with this change and 20 to 26 ms in 4 of 4 on a clean base.

[2026-12-22T18:28:23Z · bob-cli-133.1.3] Hand-off. STARTUP TIMEOUT: not reproduced in 15 launches (the exact planning command, the older code, concurrent runs, and a keyring that never starts), so the cause is not proven. The best lead is the keyring failure logged in the same second; obsidian-cabinets-e2e.cjs already isolates itself for that reason. The script now isolates the bus, names and bounds each stage, ends at once on a renderer crash or native dialog, and left no process after SIGTERM mid-run and after an app that ignores SIGTERM. FIXED ON THE WAY: a new project binding or a server restart reset a chosen row to the first one, so Return could take the wrong row; the choice now survives. MEASURED on athena: 1.94 to 2.69 ms CPU per edit in a recipe, 2.88 to 3.28 ms with 1,700 held rows, gate 12.5 ms. Real Obsidian with forced layout, 1,700 held rows: median 9.4 ms alone, 12.7 to 20.0 ms with three copies running. BUNDLE: bob-sase re-baselined to 120,568 bytes, ceiling 126,597. FOR obsidian-blocks: scripts/bob-sase-harness.cjs now exports open, recipe and until; docs/bob-sase.md is current for triggers, keys, startup and older servers. UNVERIFIED: the menu on a Mac, including its ⌃N and ⌃P hints. SYNC: -p bob-sase only, because a full sync still refuses over the unlanded bob-navigation-hotkeys build from dev_14.

[2026-12-22T18:28:29Z · bob-cli-133.1.3] Redesigned the recipe menu in plugins/bob-sase and verified it on 88d01ee4 plus this change. Real Obsidian e2e passes every stage in Source and Live Preview, 3 of 3 concurrent runs at the final code, with light and dark screenshots reviewed. Unit suite 13,628 pass, 0 fail, 8 skipped. validate, build:check and docs:check pass. Opt-in real-server tests pass. test:perf passes 55 of 57: one failure is identical on the clean base (noted on bob-cli-133.1.2), the other was a one-off under load in untouched code. bob-sase is synced to the vault and matches byte for byte.

## Dependencies

- **Depends on:** [bob-cli-133.1.2](bob-cli-133.1.2.md) ✓ · ⧖ 2026-12-22
- **Blocks:** [bob-cli-133.1.4](bob-cli-133.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.3/README.md) | [bob-cli-133.1.3](bob-cli-133.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@9a94cb2`](https://github.com/bobs-org/bob-plugins/commit/9a94cb237392c6658293f4b56dfd6f4ffd289b02) | feat(bob-sase): show documentation, keys and position in a fixed-size recipe menu | [bob-cli-133.1.3](bob-cli-133.1.3.md) | 2026-12-22 13:29:15 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.3][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-133.1.4][2] | See what the previous menu phase landed and its notes | 2 |
| read-by | [agent:bob-cli-133.1.7][3] | Check sibling phase notes and landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md

<!-- sase:referenced-by:end -->
