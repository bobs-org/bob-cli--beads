# Bead: bob-cli-s9.13.1.3 — Profile the vault and publish the baseline

[Bead Pages](../README.md) / [bob-cli-s9.13.1](bob-cli-s9.13.1.md) / bob-cli-s9.13.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.3` · **Size:** medium
**Created:** 2026-11-30 10:34:24 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

## Description

evidence: run all three plugin configurations on athena, publish sanitized JSON and Markdown artifacts, document reproduction, and verify and deploy the combined tooling.

## Notes

[2026-11-30T18:08:34Z · bob-cli-s9.13.1.3] Integration landed in bob-plugins: `npm run profile:obsidian` wraps xvfb-run around scripts/obsidian-perf.cjs; overall/startup/plugin/gesture bounds raised for the live-vault 10-run matrix (90 min / 300s / 180s / 20s); docs/develop/validation.md documents profiler commands, scratch deletion, report schema, limitations, and the budget-change policy.

Verified before the live-vault runs: node --test scripts/test-obsidian-perf.cjs 18/18; npm test unit 10662 pass / 4 skipped, perf 30/30 (editor CPU typing best 1.85 vs 2.5 ms, cursor best 8.43 vs 13.5 ms); npm run validate 12/12. BOB_CLI_DIR docs-check lint and Zensical build passed. Published-URL failure `docs/idle-agenda.md` -> `/idle-agenda/` reproduces from bob-cli `docs/develop/decisions.md` and is already tracked as bob-cli-sc.

Remaining: two unchanged 10-run/3-warmup three-scenario profiles of ~/bob on athena, sentinel scan, sase artifact create, bead note with numeric summaries, bob plugins sync --no-pull, epic-symbols, close only this phase.

## Dependencies

- **Depends on:** [bob-cli-s9.13.1.1](bob-cli-s9.13.1.1.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.13.1.2](bob-cli-s9.13.1.2.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md) | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 6 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@96266be`](https://github.com/bobs-org/bob-plugins/commit/96266bed05facb7625966627e78c9856a621d16d) | feat(obsidian-perf): document profiler and raise live-vault bounds | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:10:12 EST |
| bob-plugins | [`bob-plugins@c63e409`](https://github.com/bobs-org/bob-plugins/commit/c63e409560da3ddfb2a9cd258773b0ec79960ad3) | fix(obsidian-perf): focus live-vault notes below property cards | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:26:59 EST |
| bob-plugins | [`bob-plugins@ca85e2e`](https://github.com/bobs-org/bob-plugins/commit/ca85e2e7a7c66ba367a76e4ad6cb0f4e6d8446f1) | fix(obsidian-perf): wait for cross-file review-walk landings | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 13:43:42 EST |
| bob-plugins | [`bob-plugins@be7e1be`](https://github.com/bobs-org/bob-plugins/commit/be7e1bebd2397d2bef58136e14cefdc455247fa8) | fix(obsidian-perf): accept Tasks dataview close without #task | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:11:27 EST |
| bob-plugins | [`bob-plugins@0f49f06`](https://github.com/bobs-org/bob-plugins/commit/0f49f0663da1178cf276a89f7b791f3a4ffd0861) | fix(obsidian-perf): open notes into a markdown leaf | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:33:31 EST |
| bob-plugins | [`bob-plugins@fcc76fb`](https://github.com/bobs-org/bob-plugins/commit/fcc76fb865f253084bcada4697803df410839a11) | fix(obsidian-perf): open notes without blocking on CDP keys | [bob-cli-s9.13.1.3](bob-cli-s9.13.1.3.md) | 2026-11-30 14:44:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.3--1][1] | Need the phase scope, design file, notes, and DECISIONS before diagnosing the failed live-vault profile | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--2][1] | Read assigned phase bead after second live-vault profile failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--4][1] | Need phase scope and notes before diagnosing note-open failure | 1 |
| read-by | [agent:gm.f0][2] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
