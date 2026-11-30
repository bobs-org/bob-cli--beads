# Bead: bob-cli-s9.8 — Remove repeated note scans in props, ref list, and gmail list

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.8` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

dedupe-notes: make props show resolve roles without a vault-wide record discovery when frontmatter suffices and load its snapshot and capture targets once, merge ref list's three walks, make gmail list read each file once, and parallelize VaultSnapshot loading on the worker_threads pool.

## Notes

[2026-11-30T17:27:49Z · bob-cli-s9.8] PROPOSED FOLLOW-UP: Fix the baseline Clippy collapsible-if failure at src/native/env.rs:496 in the s9.1 DATE/gdate clock change; just check fails with -D clippy::collapsible-if on the unchanged base source, so it is outside this phase.

## Dependencies

- **Depends on:** [bob-cli-s9.1](bob-cli-s9.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10](bob-cli-s9.10.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.8/README.md) | [bob-cli-s9.8](bob-cli-s9.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
