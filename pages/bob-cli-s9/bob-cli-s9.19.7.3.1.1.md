# Bead: bob-cli-s9.19.7.3.1.1 — Record cold-index milestones and test the truncated-tail reading at 120 s

[Bead Pages](../README.md) / [bob-cli-s9.19.7.3.1](bob-cli-s9.19.7.3.1.md) / bob-cli-s9.19.7.3.1.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.19.7.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.md) · **Assignee:** `bob-cli-s9.19.7.3.1.1` · **Size:** medium
**Created:** 2026-12-05 12:22:19 EST
**Plan:** [202612/burst\_index\_tail\_acceptance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/burst_index_tail_acceptance.md)

## Description

index-tail: in bob-plugins, add idle-relative index milestones, a pre/post-index Long Task split, and a matched --idle-ms option to the background profiler with tests and docs, then run 2+2 paired diagnostics at 120 s for current master and an activation-on variant against a coordinator-off control.

## Dependencies

- **Blocks:** [bob-cli-s9.19.7.3.1.2](bob-cli-s9.19.7.3.1.2.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.19.7.3.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.19.7.3.1.1.md) | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@deebb8f`](https://github.com/bobs-org/bob-plugins/commit/deebb8f42c1f516471e5ad656e1092771230473d) | feat(bob-plugins): record cold-index profiler milestones | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2026-12-05 13:04:39 EST |
| bob-plugins | [`bob-plugins@b1937af`](https://github.com/bobs-org/bob-plugins/commit/b1937aff42d900f68a16805128239695fe8c1366) | fix(profiler): extend cold-index measurement window | [bob-cli-s9.19.7.3.1.1](bob-cli-s9.19.7.3.1.1.md) | 2026-12-05 14:53:44 EST |
