# Bead: bob-cli-s9.7 — One task index per command and aligned task-index exclusions

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.7` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

dedupe-tasks: make plan evaluate its NEXT and PENDING lanes against one shared RichTaskIndex, remove the duplicate scan in projects list, and make the Tasks index path walk honor the shared always-excluded note directories.

## Dependencies

- **Depends on:** [bob-cli-s9.1](bob-cli-s9.1.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.9](bob-cli-s9.9.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.7/README.md) | [bob-cli-s9.7](bob-cli-s9.7.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][2] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
