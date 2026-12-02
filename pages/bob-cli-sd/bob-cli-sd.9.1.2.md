# Bead: bob-cli-sd.9.1.2 — Supply the task-relate bridge and disk-based Undo snapshots

[Bead Pages](../README.md) / [bob-cli-sd.9.1](bob-cli-sd.9.1.md) / bob-cli-sd.9.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-sd.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-sd.9.md) · **Assignee:** `bob-cli-sd.9.1.2` · **Size:** medium
**Created:** 2026-12-01 16:41:14 EST · **Closed:** 2026-12-01 17:47:41 EST
**Plan:** [202612/obsidian\_moving\_relations.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/obsidian_moving_relations.md)

## Description

bridge: add ledger api.taskRelate v1, capability detection, planned write paths for complete Undo coverage, and disk post-image reads shared with merge.

## Notes

[2026-12-01T22:47:41Z · bob-cli-sd.9.1.2] Verified schema-1 bob task relate JSON emits applied plus additive planned_paths and write_images (lowercase SHA-256, null if missing). Ledger api.taskRelate v1 probes capability, preview, and apply over bobSpawnJson argv; missing write-scope is update-bob. Merge postimages and snapshotVaultDiskPaths read vault disk, not cachedRead/editor. cargo test native::task_relate 9/9; plugin relate+merge 45/45; npm test 10839 pass; npm run validate; just docs-check; just lint; vault sync of ledger 1.183.0 and nav 2.110.0 without -F.

## Dependencies

- **Depends on:** [bob-cli-sd.9.1.1](bob-cli-sd.9.1.1.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [bob-cli-sd.9.1.3](bob-cli-sd.9.1.3.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-sd.9.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md) | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7a8834c`](https://github.com/bobs-org/bob-cli/commit/7a8834c7df0e347bb2c41b50d1618ca9fc5b1065) | feat(tasks): emit planned\_paths and write\_images on task relate JSON | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2026-12-01 17:48:58 EST |
| bob-plugins | [`bob-plugins@572e833`](https://github.com/bobs-org/bob-plugins/commit/572e83369d92c111e539188cc7c9aa08e7053acd) | feat(plugins): add taskRelate API and disk Undo snapshots | [bob-cli-sd.9.1.2](bob-cli-sd.9.1.2.md) | 2026-12-01 17:49:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-sd.9.1.2][1] | Need remaining notes, DECISIONS, and design details | 6 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sd.9.1.2/README.md

<!-- sase:referenced-by:end -->
