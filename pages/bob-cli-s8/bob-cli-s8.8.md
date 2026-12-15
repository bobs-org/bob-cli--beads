# Bead: bob-cli-s8.8 — bob-plugins: period Gaps fact, coverage hint, and the When chart view

[Bead Pages](../README.md) / [bob-cli-s8](README.md) / bob-cli-s8.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6u.linker.w0` · **Assignee:** `bob-cli-s8.8` · **Size:** large
**Created:** 2026-11-30 04:07:07 EST · **Closed:** 2026-12-01 02:13:03 EST
**Plan:** [202611/gap\_time.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/gap_time.md)

## Description

period-strip-when: paint the Gaps fact and pooled coverage hint, and add When to the chart switch: a seven-day weave on weeks and tracked-over-span columns on quarters, years, and all time.

## Notes

[2026-12-01T04:24:18Z · bob-cli-s8.8--1] Verification evidence for the approved When phase (2026-12-01):
- `just docs-check` passed in monitor `vp3sdxh4q52f` / ToolRun `37c24b2a52e521e3a9f0f24423e5daf9`: lint, generated drift, strict Zensical build, published URLs (269 pages; 1,019 mentions; 65 curated links), offline lychee (84,194 OK; 0 errors), edit links (259), search smoke (141 cases), first-day tutorial, CLI media determinism, and docs tests (449 passed, 1 skipped); all implemented docs gates passed.
- The same monitor’s trailing `npm test` first failed at `scripts/test-dependent-moves-vectors.cjs` because all four plugin copies of dependent-move `README.md` and `vectors.json` lagged the canonical bob-cli fixtures. The canonical files were copied to all four plugin copies. Rerun `npm test` passed: generated build check, documentation inventory, unit suite, and performance suite (30 passed, 0 failed). `bob plugins sync` completed with 0 copied, 0 skipped, 34 unchanged.
- When preview PNG artifact refs: aligned week ribbons — `file:explicit:28b9ef15da9ca245ed58fd49`; quarter spans — `file:explicit:b22f270d6b193d52e9c2e151`; ISO-year spans — `file:explicit:26d1f9cca91cfc5b48228632`; all-time spans — `file:explicit:3c555dc8eba0126d4ef45cea`.

[2026-12-01T04:42:32Z · bob-cli-s8.8--2] Recovery verification (2026-12-01): prepared just check monitor gbytvac6dwnd exited 101 during compilation because tests/support/vault_cache.rs no longer exposed Harness::run and Harness::poison_fact, which projects_cache, snapshot_cache, and tasks_cache still use. Restored both shared helper methods; just fmt passed. A fresh prepared just check will provide the final verification evidence.

[2026-12-01T07:13:03Z · bob-cli-s8.8--7] Closed by explicit `sase stitch create -B close` after create_commit landed d3bb205c ("fix(completion): avoid cache writes during completion"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-s8.8` if more work remains.

## Dependencies

- **Depends on:** [bob-cli-s8.6](bob-cli-s8.6.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s8.7](bob-cli-s8.7.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s8.9](bob-cli-s8.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-s8.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-s8.8.md) | [bob-cli-s8.8](bob-cli-s8.8.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`eee521e`](https://github.com/bobs-org/bob-cli/commit/eee521e100369dd52541ef30a546b9b716b02736) | docs(periods): describe When chart rendering | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-11-30 23:05:11 EST |
| bob-plugins | [`bob-plugins@bacf5d5`](https://github.com/bobs-org/bob-plugins/commit/bacf5d527518ce756132347141b2c6467b243ad1) | feat(period-strip): add Gap Time When charts | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-11-30 23:06:17 EST |
| bob-cli | [`d3bb205`](https://github.com/bobs-org/bob-cli/commit/d3bb205cd60bf891b9bc3a62f78dd9efb10e84fb) | fix(completion): avoid cache writes during completion | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-12-01 02:12:11 EST |
| bob-plugins | [`bob-plugins@7e21b8d`](https://github.com/bobs-org/bob-plugins/commit/7e21b8dabb72d02ca86d3355f7e112945625caad) | test(fixtures): align dependent move expectations | [bob-cli-s8.8](bob-cli-s8.8.md) | 2026-12-01 02:18:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s8.land][1] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-sd.4.1.land][2] | Check whether the vault-cache completion owner kept the process-wide suppression flag deliberately | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s8.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.4.1.land.md

<!-- sase:referenced-by:end -->
