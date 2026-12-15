# Bead: bob-cli-78.8 — Install, verify on a vault copy, reach the MacBook, and record

[Bead Pages](../README.md) / [bob-cli-78](README.md) / bob-cli-78.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.71` · **Assignee:** `bob-cli-78.8` · **Size:** small
**Created:** 2026-10-13 03:14:28 EDT · **Closed:** 2026-10-13 06:10:28 EDT
**Plan:** [202610/subproject\_cascade.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/subproject_cascade.md)

## Description

rollout: install bob and the plugins here, verify the cascade and trigger (c) end to end on a vault copy, install on the MacBook (bob before plugins), apply the memory decisions, and leave coordination notes.

## Notes

[2026-10-13T10:06:09Z · bob-cli-78.8] Local rollout verified: just install succeeded; host reconcile JSON dry run and projects sync dry run exited 0 with no cascade changes (85 projects, 0 warnings). bob-plugins checkout is clean at 5d6392e and already current; its sync preview would downgrade installed bob-navigation-hotkeys 2.31.0 to 2.30.0 and remove cascade code, so live plugin sync was withheld. Disposable vault copy verified root→child→grandchild block/tag cascade, no-op second reconcile, prerequisite close, cascade recovery on reconcile, trigger (c) dry run and live pull-in, and projects sync dry run marker update. MacBook attempt and final cleanup/closure remain.

[2026-10-13T10:06:11Z · bob-cli-78.8] PROPOSED FOLLOW-UP: Update glossary:project-task to explain ancestor blocking through parent: (memory_glossary was explicitly declined in this phase decision).

[2026-10-13T10:10:07Z · bob-cli-78.8--1] MacBook rollout verified: prescribed install log ended with INSTALL_EXIT=0. `bob task reconcile --dry-run -f json` exited 0 (`ok: true`, `status: ok`, no warnings); `bob projects sync --dry-run` exited 0 (85 projects, 0 warnings). Since both checks passed, `bob plugins sync` exited 0 (0 copied, 0 skipped, 16 unchanged), and `bob plugins list` reports all 6 plugins synced, 0 drift, 0 not installed. Removed /tmp/bob-cli-78.8-copy. Combined with prior disposable-vault end-to-end cascade and trigger (c) verification, rollout is complete.

[2026-10-13T10:10:28Z · bob-cli-78.8--1] Verified local and MacBook install; disposable-vault cascade and trigger (c) end-to-end checks; Mac reconcile and projects dry runs passed; plugin sync/list show 6 synced with 0 drift; temporary copy removed; no epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-78.2](bob-cli-78.2.md) ✓ · ⧖ 2026-10-13
- **Depends on:** [bob-cli-78.3](bob-cli-78.3.md) ✓ · ⧖ 2026-10-13
- **Depends on:** [bob-cli-78.4](bob-cli-78.4.md) ✓ · ⧖ 2026-10-13
- **Depends on:** [bob-cli-78.6](bob-cli-78.6.md) ✓ · ⧖ 2026-10-13
- **Depends on:** [bob-cli-78.7](bob-cli-78.7.md) ✓ · ⧖ 2026-10-13
