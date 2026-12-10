# Bead: bob-cli-wc.3 — Links cabinet on record cards, Walk footer rename, and the chezmoi threshold

[Bead Pages](../README.md) / [bob-cli-wc](README.md) / bob-cli-wc.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6d.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6d.plan.md) · **Assignee:** `bob-cli-wc.3` · **Size:** large
**Created:** 2026-12-09 12:07:36 EST · **Closed:** 2026-12-09 14:03:27 EST
**Plan:** [202612/record\_ref\_plus\_and\_sections.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/record_ref_plus_and_sections.md)

## Description

links-cabinet: add the derived `links` cabinet kind to record cards (new extras hosting in the record foot), show hidden-only and broken-only cabinets, rename the record footer to Walk, and set `open_up_to: 10` in Bryan's chezmoi Bob config.

## Notes

[2026-12-09T19:03:12Z · bob-cli-wc.3] PROPOSED FOLLOW-UP: tree-index perf test test-ledger-tools-nav-groups-tree-performance.cjs ("tree index builds 8,000 files within 30 ms") failed twice under high machine load (31.98ms and 31.83ms vs 30ms budget, load 10.8-14.4) during the full npm test run, then passed on the clean base (a33fd6e8) and 3/3 plus the full 48-test perf suite on the merged tree. Untouched by this phase; looks like a load flake, consider a flake bead or a looser budget.

[2026-12-09T19:03:18Z · bob-cli-wc.3] Live Obsidian pass unavailable in this environment (no display/Obsidian here): Reading and Live Preview wide/narrow widths, keyboard focus, reduced motion, and forced colors were covered by unit tests and styles only, not by a live vault pass. Zettel checks (plan_mode_is_a_gate, sase_is_a_meta_harness) not performed.

## Dependencies

- **Depends on:** [bob-cli-wc.2](bob-cli-wc.2.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-wc.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.3.md) | [bob-cli-wc.3](bob-cli-wc.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3f72131`](https://github.com/bobs-org/bob-cli/commit/3f72131ee3889acae36ecf7a6314e2f187ede8f3) | feat(record-links): Links cabinet, Walk footer, and record threshold | [bob-cli-wc.3](bob-cli-wc.3.md) | 2026-12-09 14:04:57 EST |
| bob-plugins | [`bob-plugins@18a3f3d`](https://github.com/bobs-org/bob-plugins/commit/18a3f3df21ccf6fefec17f6fa5f6726f24d9a2c2) | feat(record-links): derived Links cabinet and Walk footer on record cards | [bob-cli-wc.3](bob-cli-wc.3.md) | 2026-12-09 14:05:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-wc.8.5.land--2][1] | Reread descendant notes for full nested closeout review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-wc.8.5.land.md

<!-- sase:referenced-by:end -->
