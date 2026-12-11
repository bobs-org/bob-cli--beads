# Bead: bob-cli-x0.2 — RefsCore scope filter, ranker seam, and picker state (bob-mac-capture)

[Bead Pages](../README.md) / [bob-cli-x0](README.md) / bob-cli-x0.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8y.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8y.plan.md) · **Assignee:** `bob-cli-x0.2` · **Size:** medium
**Created:** 2026-12-11 08:07:57 EST · **Closed:** 2026-12-11 09:23:40 EST
**Plan:** [202612/refs\_cmd\_p\_scope\_filter.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_cmd_p_scope_filter.md)

## Description

core: in bob-mac-capture's portable RefsCore, decode and round-trip `parent_chain`, add the scope-filter value with its membership predicate, apply it at the kind-scope seam of RefsRanker and RefsTabsRanker, build the pure picker state (rows, groups, counts, A4 selection rules, key-based commit, revalidation), and add `refs-rank --project`, all with RefsCoreTests.

## Notes

[2026-12-11T14:23:40Z · bob-cli-x0.2--1] Verified portable-check passed (3,365 tests, one existing skip); the macOS app build succeeded and all four test targets typechecked; exact-SHA Scripts/macos-ci-check passed on snapshot 072113cb00b077958c60e236caf2148fc582d931 (workflow 48795265122).

## Dependencies

- **Blocks:** [bob-cli-x0.3](bob-cli-x0.3.md) ◐ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-x0.2.md) | [bob-cli-x0.2](bob-cli-x0.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@442fb6a`](https://github.com/bobs-org/bob-mac-capture/commit/442fb6a01d733e631a1bbf5c9b6f6a94f0b62438) | feat(refs): add project scoped filtering | [bob-cli-x0.2](bob-cli-x0.2.md) | 2026-12-11 08:45:12 EST |
