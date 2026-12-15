# Bead: bob-cli-pl.9.1.2.1.2 — Repair pane-local title and Properties foot arbitration

[Bead Pages](../README.md) / [bob-cli-pl.9.1.2.1](bob-cli-pl.9.1.2.1.md) / bob-cli-pl.9.1.2.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-pl.9.1.2` · **Assignee:** `bob-cli-pl.9.1.2.1.2` · **Size:** medium
**Created:** 2026-11-26 03:28:46 EST · **Closed:** 2026-11-26 05:54:39 EST
**Plan:** [202611/bank\_area\_arbitration\_repair.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bank_area_arbitration_repair.md)

## Description

bank-mount-lifecycle: fix the duplicate-foot and second-pane Area-loss failures through production lifecycle paths while preserving fail-open native access.

## Notes

[2026-11-26T10:54:23Z · bob-cli-pl.9.1.2.1.2] PROPOSED FOLLOW-UP: Run Athena Bank lifecycle slice in real Obsidian on current bytes and retain title/foot owner evidence for proof-rollout phase 1.4

[2026-11-26T10:54:39Z · bob-cli-pl.9.1.2.1.2] Pane-local foot/title arbitration repaired: Track prunes only disconnected mounts preserving live peer per pane; yielding Bank prunes stale while preserving Area; Bank frontmatter deferred re-checks Area at fire time so stale callbacks cannot steal ownership. Offline: 27/27 home-card-host (4 new lifecycle tests), 102/102 foot/frontmatter/bank-setup, 74/74 bank-cards/title/live/ownership; npm build and build:check pass; fragments under 1000 lines. Athena real-Obsidian Bank lifecycle slice recorded as follow-up for proof-rollout 1.4; this host has no Obsidian/Xvfb.

## Dependencies

- **Depends on:** [bob-cli-pl.9.1.2.1.1](bob-cli-pl.9.1.2.1.1.md) ✓ · ⧖ 2026-11-26
- **Blocks:** [bob-cli-pl.9.1.2.1.3](bob-cli-pl.9.1.2.1.3.md) ✓ · ⧖ 2026-11-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-pl.9.1.2.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-pl.9.1.2.1.2/README.md) | [bob-cli-pl.9.1.2.1.2](bob-cli-pl.9.1.2.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@3af803f`](https://github.com/bobs-org/bob-plugins/commit/3af803f932ac3691efa66bd6654a20cbd8b3ea01) | fix(plugins): pane-local bank foot and frontmatter arbitration | [bob-cli-pl.9.1.2.1.2](bob-cli-pl.9.1.2.1.2.md) | 2026-11-26 05:55:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-pl.9.1.2.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:research.6h.cld][2] | Determine which bank/area arbitration fixes landed | 1 |
| read-by | [agent:research.6h.gem][3] | Audit exact done vs canceled status of every phase in canceled epics pl and q6 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-pl.9.1.2.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6h.gem/README.md

<!-- sase:referenced-by:end -->
