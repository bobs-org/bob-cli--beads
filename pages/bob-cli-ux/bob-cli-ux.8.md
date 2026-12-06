# Bead: bob-cli-ux.8 — Cycler project cancel and reopen

[Bead Pages](../README.md) / [bob-cli-ux](README.md) / bob-cli-ux.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kg](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kg.md) · **Assignee:** `bob-cli-ux.8` · **Size:** medium
**Created:** 2026-12-06 09:02:26 EST · **Closed:** 2026-12-06 13:40:50 EST
**Plan:** [202612/project\_cancel\_takes\_its\_work.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_cancel_takes_its_work.md)

## Description

cycler: In task-status-cycler, Alt+[ into Cancelled and Alt+] out of it on a ^prj go through bob. Ranges, transclusions, and rescues settle. Remove resident recovery on cancel, fix the local fallback so it adds and strips [cancelled::], copy the offer_close vectors, and stay within the bundle budget.

## Notes

[2026-12-06T18:40:33Z · bob-cli-ux.8] PROPOSED FOLLOW-UP: test-plugin-build mixin gate fails on clean tree too — BobLedgerToolsProjectLifecycleMixin (bead 6, 177-plugin-project-lifecycle-api.js) is never added to the ledger-tools install list in its install fragment; fix there, not in cycler

[2026-12-06T18:40:50Z · bob-cli-ux.8] Cycler delegates ^prj cancel/reopen to bob via projectLifecycle; ranges/transclusions/rescues settle once; resident recovery removed on cancel paths; fallback stamps [cancelled::]; offer_close SV27 copied with takes-N-with-it suffix; 1181 cycler tests pass; bundle ceiling raised by review to 1758654; docs+manifest updated; plugins sync deployed task-status-cycler. Pre-existing ledger-tools mixin gate failure recorded as follow-up.

## Dependencies

- **Depends on:** [bob-cli-ux.5](bob-cli-ux.5.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-ux.6](bob-cli-ux.6.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-ux.9](bob-cli-ux.9.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ux.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.8/README.md) | [bob-cli-ux.8](bob-cli-ux.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@11195e7`](https://github.com/bobs-org/bob-plugins/commit/11195e7a3796cfc271a21a614eba76553a2ef5db) | feat(task-status-cycler): route ^prj cancel/reopen through bob's project lifecycle | [bob-cli-ux.8](bob-cli-ux.8.md) | 2026-12-06 13:41:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.8][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.8/README.md

<!-- sase:referenced-by:end -->
