# Bead: bob-cli-s9.8 — Remove repeated note scans in props, ref list, and gmail list

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.8` · **Size:** medium
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-11-30 12:48:24 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

dedupe-notes: make props show resolve roles without a vault-wide record discovery when frontmatter suffices and load its snapshot and capture targets once, merge ref list's three walks, make gmail list read each file once, and parallelize VaultSnapshot loading on the worker_threads pool.

## Notes

[2026-11-30T17:27:49Z · bob-cli-s9.8] PROPOSED FOLLOW-UP: Fix the baseline Clippy collapsible-if failure at src/native/env.rs:496 in the s9.1 DATE/gdate clock change; just check fails with -D clippy::collapsible-if on the unchanged base source, so it is outside this phase.

[2026-11-30T17:48:24Z · bob-cli-s9.8] Implemented role-resolution fast paths, shared ref-list path inventory, parallel deterministic snapshot reads, and a single Gmail list scan preserving frontmatter-only hidden-mail indexing. Verified with full workspace tests and the focused Gmail regression test; benchmark and strace acceptance showed fewer scans/opens. just check remains blocked by the unchanged baseline Clippy collapsible-if in src/native/env.rs:496, recorded as a proposed follow-up. No epic symbols remain.

## Dependencies

- **Depends on:** [bob-cli-s9.1](bob-cli-s9.1.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.10](bob-cli-s9.10.md) ✓ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.8/README.md) | [bob-cli-s9.8](bob-cli-s9.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3906f7d`](https://github.com/bobs-org/bob-cli/commit/3906f7d2168d1c44ec64679e5c784504f9248d36) | perf(scans): deduplicate reads across list commands | [bob-cli-s9.8](bob-cli-s9.8.md) | 2026-11-30 12:49:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.8][1] | Need this phase's full notes and design before implementation | 3 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.8/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
