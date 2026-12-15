# Bead: bob-cli-sa.4 — Docs rewrite and per-family live acceptance

[Bead Pages](../README.md) / [bob-cli-sa](README.md) / bob-cli-sa.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6x.linker.w0` · **Assignee:** `bob-cli-sa.4` · **Size:** medium
**Created:** 2026-11-30 12:36:39 EST · **Closed:** 2026-11-30 19:33:18 EST
**Plan:** [202611/cabinet\_minus\_zero\_dash\_ladder.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_minus_zero_dash_ladder.md)

## Description

docs-acceptance: rewrite the cabinets reference and every card page that documents the old keys, add a live arm, preview, and `--` check for each card family to the real-Obsidian cabinets e2e, fix what it finds, and deploy.

## Notes

[2026-12-01T00:33:04Z · bob-cli-sa.4] PROPOSED FOLLOW-UP: bob-cli docs:check over budget on docs/reference/json-outputs.md (6008), mac-capture/capture-panel.md (6010), and mac-capture/protocol.md (6025) — reproduced against current bob-cli master; this phase’s plugin docs are in budget

[2026-12-01T00:33:18Z · bob-cli-sa.4] Docs rewritten to - / -0 / --; offline cabinets e2e 10/10; live athena e2e GO-PENDING-VISUAL-REVIEW 315/315 with 99 screenshots and 13 family-armed shots; no vault writes or bob spawns from family gestures; bob plugins sync up to date; no leftover epic-symbols. Plugin docs:check clean; bob-cli reference budget overruns recorded as follow-up.

## Dependencies

- **Depends on:** [bob-cli-sa.3](bob-cli-sa.3.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-sa.5](bob-cli-sa.5.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sa.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sa.4/README.md) | [bob-cli-sa.4](bob-cli-sa.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@ddf0213`](https://github.com/bobs-org/bob-plugins/commit/ddf02135768566d51ceb70a2d4afe074a388c17e) | docs(cabinets): rewrite keys to -0/-- and add per-family e2e | [bob-cli-sa.4](bob-cli-sa.4.md) | 2026-11-30 19:34:42 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sa.4][1] | Need the phase scope, notes, and design file before continuing remaining e2e work | 5 |
| read-by | [agent:bob-cli-sa.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md

<!-- sase:referenced-by:end -->
