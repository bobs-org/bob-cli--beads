# Bead: bob-cli-s9.10 — Move the remaining scanning commands onto the shared cache

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.10

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.10` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

cache-notes: extend the cache with note-level fact namespaces (frontmatter and roles, project scan, ref rows, gmail receipts, stats task records, capture targets) and migrate every benchmarked scanning command still well above the stat-walk floor.

## Notes

[2026-11-30T16:38:08Z · 1ib--code] GUARD (breakage review): Every note-level cache namespace added here must include the running build identity; a different binary with the same CARGO_PKG_VERSION must not trust its facts. Add a cross-binary test for every consumer. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.8](bob-cli-s9.8.md) ✓ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.9](bob-cli-s9.9.md) ✓ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.10/README.md) | [bob-cli-s9.10](bob-cli-s9.10.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Identify existing notes and exact guard-note targets from the approved plan | 4 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
