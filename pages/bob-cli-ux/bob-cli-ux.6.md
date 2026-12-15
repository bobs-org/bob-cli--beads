# Bead: bob-cli-ux.6 — Ledger-tools project lifecycle API

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.6` · **Size:** small
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 13:14:16 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

lifecycle-api: Add a desktop-only api.projectLifecycle to bob-ledger-tools (capability, preview, cancel, reopen, settle). It saves dirty editors, then spawns bob projects with -o -f json. Includes tests.

## Notes

[2026-12-06T18:14:16Z · bob-cli-ux.6] Implemented desktop-only bob-ledger-tools api.projectLifecycle v1 with cached capability, preview/cancel/reopen/settle JSON delegation and editor saves before writes; verified focused tests (4/4), plugin build check, docs check (449 passed, 1 skipped), sync deployment, and no remaining epic symbols.

## Dependencies

- **Depends on:** [bob-cli-ux.4](bob-cli-ux.4.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.7](bob-cli-ux.7.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.8](bob-cli-ux.8.md) ✓ · ⧖ 2026-12-06

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.6][1] | Confirming this assigned phase is closed before finalizing | 2 |
| read-by | [agent:bob-cli-ux.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.6/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
