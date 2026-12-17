# Bead: bob-cli-104.1 — Isolate bob-plugins docs-check from the caller's cargo target and from concurrent runs

[Bead Pages](../README.md) / [bob-cli-104](README.md) / bob-cli-104.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.61.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.61.plan.md) · **Assignee:** `bob-cli-104.1` · **Size:** small
**Created:** 2026-12-16 09:14:40 EST · **Closed:** 2026-12-16 09:29:52 EST
**Plan:** [202612/ranked\_beads\_fix\_train.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ranked_beads_fix_train.md)

## Description

docs-check-isolation: give the managed bob-cli cache clone its own per-run CARGO_TARGET_DIR and serialize or isolate its docs output, fixing bob-cli-wx and bob-cli-zw in bob-plugins scripts/docs-check.sh.

## Notes

[2026-12-16T14:29:41Z · bob-cli-104.1] Phase docs-check-isolation done. Beads: bob-cli-wx (CARGO_TARGET_DIR inheritance), bob-cli-zw (concurrent cache race). Changed in bob-plugins: scripts/docs-check.sh (cache clone builds with CARGO_TARGET_DIR=$cache_root/target, lock $cache_root/docs-check.lock via flock with mkdir fallback, user-owned paths unchanged) and scripts/test-docs-check.mjs (3 new tests). Verified: node --test scripts/test-docs-check.mjs 11/11 pass; npm run docs:check exit 0 (449 passed, 1 skipped); npm run build:check exit 0. Isolation evidence: cache target /home/bryan/.cache/bob-plugins-docs/target/debug/bob mtime 09:26 during docs:check, caller target has no debug/bob; lock file docs-check.lock present. No epic DECISIONS branch applies to this phase (decisions govern later phases). bob plugins sync not forced: refuses on other checkouts uncommitted builds (already landed), and this change touches scripts/ only with no bundle change (build:check clean). Commit lands via host finalizer.

[2026-12-16T14:29:52Z · bob-cli-104.1] Verified: node --test scripts/test-docs-check.mjs 11/11 pass (8 existing + 3 new: sentinel isolation, user-owned passthrough, concurrent serialization); npm run docs:check exit 0; npm run build:check exit 0; cache build wrote only cache-owned target with lock held, caller target untouched.

## Dependencies

- **Blocks:** [bob-cli-104.2](bob-cli-104.2.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-104.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.1/README.md) | [bob-cli-104.1](bob-cli-104.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@7af52d3`](https://github.com/bobs-org/bob-plugins/commit/7af52d3155b953dff624e38dd4aed0ea0723ddef) | fix(docs-check): isolate cache clone target dir and serialize concurrent runs | [bob-cli-104.1](bob-cli-104.1.md) | 2026-12-16 09:30:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-104.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:bob-cli-104.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-104.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-104.land.md

<!-- sase:referenced-by:end -->
