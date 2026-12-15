# Bead: bob-cli-42.4 — Connect safe keyboard actions and synchronous linked-task shells

[Bead Pages](../README.md) / [bob-cli-42](README.md) / bob-cli-42.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.05.linker.w0` · **Assignee:** `bob-cli-42.4` · **Size:** medium
**Created:** 2026-10-03 16:27:20 EDT · **Closed:** 2026-10-03 18:15:44 EDT
**Plan:** [202610/ctrl\_shift\_p\_task\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/ctrl_shift_p_task_card.md)

## Description

card-dispatch: route card gestures through existing stages and writers, guarantee immediate focus and safe asynchronous resolution, and add a pilot setting.

## Notes

[2026-10-03T22:15:44Z · bob-cli-42.4] Connected Task Card gestures to existing stages and writers, kept direct Depends on entry, passed frozen priority previews through Ready and Pending Work Log paths, added the fail-closed pilot setting, and guarded Task Link load, replacement, source-change, failure, and unload races. Verified 726 targeted tests, syntax/JSON/diff checks, and source-to-vault sync; the post-sync dry run reports up to date. epic-symbols reported no leftovers.

[2026-10-03T22:22:26Z · bob-cli-42.4] Verified Task Card dispatch coverage across 713 focused tests, manifest validation (6/6 plugins), git diff checks, and JavaScript syntax. The bob-navigation-hotkeys source is up to date in the vault; epic-symbols reports no leftovers.

## Dependencies

- **Depends on:** [bob-cli-42.3](bob-cli-42.3.md) ✓ · ⧖ 2026-10-03
- **Blocks:** [bob-cli-42.5](bob-cli-42.5.md) ✓ · ⧖ 2026-10-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-42.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-42.4/README.md) | [bob-cli-42.4](bob-cli-42.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b3269d9`](https://github.com/bobs-org/bob-plugins/commit/b3269d9b95bd752ce0478dc5c385ebc19dfbcb44) | feat(navigation): connect task card actions and safe link resolution | [bob-cli-42.4](bob-cli-42.4.md) | 2026-10-03 18:32:24 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-42.4][1] | Need the phase scope and design file | 3 |
| read-by | [agent:bob-cli-42.5][2] | Need prior phase notes for schedule-input integration | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-42.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-42.5/README.md

<!-- sase:referenced-by:end -->
