# Bead: bob-cli-109.2 — bob capture -T/--took answer flag

[Bead Pages](../README.md) / [bob-cli-109](README.md) / bob-cli-109.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9k.plan.md) · **Assignee:** `bob-cli-109.2` · **Size:** medium
**Created:** 2026-12-16 15:56:06 EST · **Closed:** 2026-12-17 04:48:58 EST
**Plan:** [202612/took\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/took_card.md)

## Description

took-flag: expose the engine as the additive -T/--took answer on one whole-item !note:id close, covering the open-task close, the already-done ledger-only settle, took_* refusals, the stale-window guard, JSON and human receipts, and capture/JSON/hooks docs.

## Notes

[2026-12-17T09:48:58Z · bob-cli-109.2] Wired additive bob capture -T/--took on one whole-item !note:id. Verified: 11 CLI tests (open, already-done ledger-only, zero consume, dry-run, expect-windows, refusals, not_applicable reasons, flag-guard, assemble golden vs x=1read=!1 except identity tomato), rollback lib test, capture_flag_guard spec match, help_options alpha, just docs-gen and docs-check, cargo fmt, unused as_str now used in CLI error mapping. Epic-symbols: none leftover. Did not close parent bob-cli-109.

[2026-12-17T10:23:48Z · bob-cli-109.2--1] Recovery: added capture:took FreeText completion kinds decision so every_value_arg_has_a_decision passes. just check had failed on -p bob-obsidian --lib.

## Dependencies

- **Depends on:** [bob-cli-109.1](bob-cli-109.1.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [bob-cli-109.3](bob-cli-109.3.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-109.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.2.md) | [bob-cli-109.2](bob-cli-109.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`a0d333e`](https://github.com/bobs-org/bob-cli/commit/a0d333ee7da7ce632f6d0b13894dd1db7c417e5a) | feat(capture): add -T/--took to record a past Pomodoro on one !note:id close | [bob-cli-109.2](bob-cli-109.2.md) | 2026-12-17 06:13:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-109.1.1.land][1] | Check whether the -T flag phase commit has landed | 2 |
| read-by | [agent:bob-cli-109.2--2][2] | Confirm phase bead status before submitting host completion | 1 |
| read-by | [agent:bob-cli-109.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:jh][4] | Determine if the task_complete.rs integration break is already known | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-109.1.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.2.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-109.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.jh/README.md

<!-- sase:referenced-by:end -->
