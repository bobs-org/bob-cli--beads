# Bead: bob-cli-sq.4 — Ledger-tools anatomy forest pinned to the TA vectors

[Bead Pages](../README.md) / [bob-cli-sq](README.md) / bob-cli-sq.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.71.linker.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.71.linker.w0.md) · **Assignee:** `bob-cli-sq.4` · **Size:** medium
**Created:** 2026-12-01 11:51:30 EST · **Closed:** 2026-12-01 14:43:19 EST
**Plan:** [202612/task\_anatomy\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_anatomy_marks.md)

## Description

anatomy-forest: add a cached, pure taskAnatomyForest to bob-ledger-tools, built from its own twins, that reproduces every TA vector. Copy the vectors byte for byte and guard that copy.

## Notes

[2026-12-01T19:43:19Z · bob-cli-sq.4] anatomy-forest landed: new ledger fragment 264-plugin-task-anatomy-model.js exposes taskAnatomyForest/taskAnatomyForestForDoc (WeakMap doc cache + #task prefilter, never throws), reusing the ledger req forest (139) and drawer twin (138a) and porting link/log/wire grammars with taskAnatomy names. TA vectors.json+README copied byte-for-byte to scripts/fixtures/task_anatomy/; new vector + copy-guard tests registered in test:unit. Verified: all 24 TA cases reproduce byte-exact rows; Rust lib task_anatomy tests 2/2 green; plugin build:check + validate-manifests + docs:inventory:check green; full test:unit 10801 pass 0 fail; bob plugins sync deployed. No epic-symbol entries. No memory edits (none authorized for this phase).

## Dependencies

- **Depends on:** [bob-cli-sq.2](bob-cli-sq.2.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [bob-cli-sq.3](bob-cli-sq.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sq.5](bob-cli-sq.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-sq.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.4/README.md) | [bob-cli-sq.4](bob-cli-sq.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c239fe9`](https://github.com/bobs-org/bob-plugins/commit/c239fe987165a1fac8a30f3141d7d56c34653a3f) | feat(bob-ledger-tools): add task anatomy forest model with vector fixtures | [bob-cli-sq.4](bob-cli-sq.4.md) | 2026-12-01 14:44:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sq.4][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-sq.4/README.md

<!-- sase:referenced-by:end -->
