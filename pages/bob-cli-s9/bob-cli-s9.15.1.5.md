# Bead: bob-cli-s9.15.1.5 — Share dependency and link mark scans

[Bead Pages](../README.md) / [bob-cli-s9.15.1](bob-cli-s9.15.1.md) / bob-cli-s9.15.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.15](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.md) · **Assignee:** `bob-cli-s9.15.1.5` · **Size:** medium
**Created:** 2026-12-01 16:52:05 EST · **Closed:** 2026-12-01 20:01:40 EST
**Plan:** [202612/plugin\_editor\_hot\_path.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_editor_hot_path.md)

## Description

link-marks: migrate dependency, BLOCKS, relation, block-fold, task-link, frees, off-clock, and keep-moving marks to shared facts while preserving all refresh effects and interactions.

## Notes

[2026-12-02T00:58:53Z · bob-cli-s9.15.1.5] PROPOSED FOLLOW-UP: Re-run and stabilize the editor update CPU and task-link API p95 gates — this host measured typing at 14.90 ms vs 14 ms and keystroke p95 at 13.30 ms vs 12 ms; the clean-base editor gate also exceeded budget on cursor at 15.67 ms.

[2026-12-02T01:01:40Z · bob-cli-s9.15.1.5] Shared visible facts and incremental mark updates implemented for dependency, BLOCKS, relation, block folds, task links, frees, off-clock, keep-moving, and event-time marks. Scoped 210 editor tests passed; focused production/counter tests passed; npm build and build:check passed; bob plugins sync completed; epic-symbol check was clear. Full test:perf had timing overruns (editor typing 14.90/14 ms and task-link p95 13.30/12 ms); the editor CPU gate also exceeded on clean base, with follow-up recorded.

## Dependencies

- **Depends on:** [bob-cli-s9.15.1.1](bob-cli-s9.15.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-s9.15.1.8](bob-cli-s9.15.1.8.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.15.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md) | [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@d9f08fb`](https://github.com/bobs-org/bob-plugins/commit/d9f08fb55e0bfc715fd66172e27288eb67caad73) | feat(ledger-tools): share visible editor mark facts | [bob-cli-s9.15.1.5](bob-cli-s9.15.1.5.md) | 2026-12-01 20:38:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.5][1] | Need the phase scope, design file, notes, and governing decisions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.5/README.md

<!-- sase:referenced-by:end -->
