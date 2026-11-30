# Bead: bob-cli-s9.9 — Shared incremental vault cache with the Tasks index as first consumer

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.9

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.9` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

cache-core: build one content-keyed per-file fact cache in the bob CLI cache directory (stat inventory, fingerprints, racy-entry rule, versioned namespaces, atomic best-effort writes, BOB_NO_CACHE bypass) and move the Tasks index onto it with differential tests proving cached equals uncached.

## Notes

[2026-11-30T16:38:03Z · 1ib--code] GUARD (breakage review): Every cache namespace must fingerprint the running build, so binaries with the same CARGO_PKG_VERSION never trust one another's facts. Prefer current_exe stat identity (size, mtime_ns, inode where available). Add a differential test that writes facts with this binary and proves a copy at another path rebuilds them. Source: research:202611/bob_cli_s9_breaking_change_review.md and research:202611/bob_cli_s9_breaking_change_review_followup.md.

## Dependencies

- **Blocks:** [bob-cli-s9.10](bob-cli-s9.10.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.12](bob-cli-s9.12.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Depends on:** [bob-cli-s9.7](bob-cli-s9.7.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.9/README.md) | [bob-cli-s9.9](bob-cli-s9.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check guard-note history immediately before adding plan-required notes | 4 |
| read-by | [agent:gm][2] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][3] | Follow-up risk review: check worker notes for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
