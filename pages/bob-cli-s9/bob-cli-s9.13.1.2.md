# Bead: bob-cli-s9.13.1.2 — Plugin bundle and editor CPU budgets

[Bead Pages](../README.md) / [bob-cli-s9.13.1](bob-cli-s9.13.1.md) / bob-cli-s9.13.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.2` · **Size:** medium
**Created:** 2026-11-30 10:34:24 EST · **Closed:** 2026-11-30 10:58:33 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

## Description

budgets: add checked-in bundle ceilings and a synthetic editor-update CPU gate that executes production registered extensions, with baseline evidence and npm test integration.

## Notes

[2026-11-30T15:58:33Z · bob-cli-s9.13.1.2] Budgets land in bob-plugins (SHA 460476d8): scripts/plugin-bundle-budgets.json ceilings 12 bundles at ceil(bytes*1.05) (ledger-tools 8752094, navigation 5713121, total ~17.6MB) gated by scripts/test-plugin-bundle-budgets.cjs (rejects invalid/missing/stale/new-ceiling cases, wired into test:unit after test-plugin-build); synthetic editor-update CPU gate scripts/test-editor-update-cpu-performance.cjs drives 9 ledger hotspot ViewPlugins + production titleSlot updateListener + both chips ViewPlugins on a 2000-line/183-chip daily note plus 126-line bank note (typing best 1.93 vs 2.5ms budget, cursor best 8.28 vs 13.5ms budget, budgets = max-baseline-best x1.25 rounded up to 0.5ms; expensive-update breach test included), wired as the only addition to serial test:perf. Verified: npm run validate 12/12, test:unit 10612 pass 0 fail (4 pre-existing skips), test:perf 30/30 pass with all prior budgets intact, docs inventory clean, zero product/src changes (cabinets rendering untouched). bob plugins sync is a no-op for this phase (no bundle bytes changed); ledger-tools/mail overwrite refusal is sibling ws bob-cli_17 uncommitted build 1c01e1a still RUNNING — left untouched per overwrite guard, no -F.

## Dependencies

- **Blocks:** [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.2/README.md) | [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@3494568`](https://github.com/bobs-org/bob-plugins/commit/349456833baf38284905495c3263cbeb93cfde46) | feat(perf): enforce plugin bundle ceilings and synthetic editor-update CPU budgets | [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) | 2026-11-30 10:59:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.2][1] | check prior work remainder | 2 |
| read-by | [agent:bob-cli-s9.13.1.3--1][2] | Need budgets phase notes for evidence integration | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][3] | Verify original synthetic editor and bundle budget scope and notes | 1 |
| read-by | [agent:bob-cli-sa.land][4] | Check whether existing bead tracks the editor update CPU gate failure proposed by bob-cli-sa.3 | 1 |
| read-by | [agent:gm.f0][5] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
