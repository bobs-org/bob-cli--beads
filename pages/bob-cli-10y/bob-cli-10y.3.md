# Bead: bob-cli-10y.3 — Session mark basket, Bank Flag Card, and live flag chips

[Bead Pages](../README.md) / [bob-cli-10y](README.md) / bob-cli-10y.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9s.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9s.plan.md) · **Assignee:** `bob-cli-10y.3` · **Size:** medium
**Created:** 2026-12-18 20:44:20 EST · **Closed:** 2026-12-19 02:12:08 EST
**Plan:** [202612/flagged\_bank\_row\_groups.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/flagged_bank_row_groups.md)

## Description

plugin-basket-card-chips: add bob-ledger-tools session basket, Alt+M marking, cursor-persistent amber gutter rail, floating pill, BankFlagCardModal with guarded Undo, live/reading flag chips, and task-link-marks exclusion.

## Notes

[2026-12-19T07:12:08Z · bob-cli-10y.3] Implemented bob-plugins session mark basket, Alt+M/Alt+Shift+M marking, cursor-persistent amber gutter rail, floating staging bar, BankFlagCardModal (proseField S19 + bobCardWireCloseKeys + Enter/Shift+Enter <C-o> jump + guarded Undo), live/reading BankFlagChipWidget, and task-link-marks |⚑ exclusion. Verified npm run build (9/9), docs:inventory:check, validate-manifests (12/12), test:unit (12949 pass, 0 fail, 7 pre-existing skips; test-ledger-tools-bank-flag.cjs 10/10, test-prose-field-roles.cjs 3/3, test-plugin-bundle-budgets.cjs 2/2, test-ledger-tools-stats-block.cjs 15/15), test:perf (53/53), and bob plugins sync --no-pull (2 copied, 0 skipped).

## Dependencies

- **Depends on:** [bob-cli-10y.2](bob-cli-10y.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [bob-cli-10y.4](bob-cli-10y.4.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10y.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10y.3/README.md) | [bob-cli-10y.3](bob-cli-10y.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@608784a`](https://github.com/bobs-org/bob-plugins/commit/608784a7802aef7b9dc0a16911a32e43dd1249fa) | feat(bank): add session mark basket, Bank Flag Card, and live flag chips | [bob-cli-10y.3](bob-cli-10y.3.md) | 2026-12-19 02:23:18 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10y.3][1] | Double check acceptance criteria and recorded notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10y.3/README.md

<!-- sase:referenced-by:end -->
