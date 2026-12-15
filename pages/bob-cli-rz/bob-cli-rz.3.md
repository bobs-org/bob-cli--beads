# Bead: bob-cli-rz.3 — Outline router fix and the derived Prose cabinet

[Bead Pages](../README.md) / [bob-cli-rz](README.md) / bob-cli-rz.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.3` · **Size:** medium
**Created:** 2026-11-29 06:21:05 EST · **Closed:** 2026-11-29 07:24:47 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

## Description

prose_cabinet: fixes the semantic toggle so Outline routes to its delegated prose fold. Adds a rank-45 `prose` cabinet kind and a read-only navGroupsTree child accessor with a built notification. Adds a passive provider that lists direct child prose notes on area, project, and prose cards and repaints affected cards when parents change. Also covers its tests and the plugin docs for the new `_` behavior.

## Notes

[2026-11-29T12:24:47Z · bob-cli-rz.3] Prose cabinet done: Outline toggle now routes via delegated prose fold; prose kind rank 45; navGroupsTreeChildrenOf + onBuilt; new 241tc passive provider (direct child prose on area/project/prose, digest paintKey, OnBuilt repaint of both parents); 15 prose unit tests + 2 Outline key tests, all green; full npm test exit 0 (10524 pass); docs updated (cabinets, area-project, prose-card); bumped to 1.179.0, built, docs:check passed, bob plugins sync deployed. Verified: targeted 97/97, full suite 0 failures.

## Dependencies

- **Depends on:** [bob-cli-rz.2](bob-cli-rz.2.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [bob-cli-rz.4](bob-cli-rz.4.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.3/README.md) | [bob-cli-rz.3](bob-cli-rz.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@9350c15`](https://github.com/bobs-org/bob-plugins/commit/9350c1522cea03f444698803c2c0f7ce2b107f43) | feat(cabinets): outline router fix and derived prose cabinet | [bob-cli-rz.3](bob-cli-rz.3.md) | 2026-11-29 07:25:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-rz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-rz.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md

<!-- sase:referenced-by:end -->
