# Bead: bob-cli-s9.1 — Scan benchmark harness and the DATE=gdate clock fix

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.1` · **Size:** medium
**Created:** 2026-11-30 10:22:03 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

## Description

bench-clock: add a stdlib-Python benchmark for read-only scanning bob commands (median/p95, A/B across binaries, DATE=gdate mode), then stop bob spawning a date process per clock read, memoize the configured timezone, and hoist per-item clock reads out of project parsing.

## Dependencies

- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.7](bob-cli-s9.7.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.8](bob-cli-s9.8.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.1.md) | [bob-cli-s9.1](bob-cli-s9.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`36a3ef6`](https://github.com/bobs-org/bob-cli/commit/36a3ef602e99cebb892e783978c714ddb69f93a6) | perf(scans): benchmark read-only commands and cache clock setup | [bob-cli-s9.1](bob-cli-s9.1.md) | 2026-11-30 11:03:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:gm][1] | Map phase dependencies for breaking-change review | 1 |
| read-by | [agent:gm.f0][2] | Follow-up risk review: check worker notes on in-progress phases for new breakage facts | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
