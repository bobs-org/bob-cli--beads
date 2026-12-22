# Bead: bob-cli-134.1.2 — Warn when a captured block link finds nothing

[Bead Pages](../README.md) / [bob-cli-134.1](bob-cli-134.1.md) / bob-cli-134.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-134--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-134.md) · **Assignee:** `bob-cli-134.1.2` · **Size:** medium
**Created:** 2026-12-22 12:12:29 EST · **Closed:** 2026-12-22 13:20:00 EST
**Plan:** [202612/draft\_task\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/draft_task_links.md)

## Description

broken-link-warning: add the non-blocking unresolved_block_link capture warning, in dry runs and real captures, for block links typed in the draft whose note or block ID does not exist in the settled result.

## Notes

[2026-12-22T18:19:52Z · bob-cli-134.1.2] PROPOSED FOLLOW-UP: scripts/dev/bench_capture copies the whole live Bob CLI cache for each binary — seed_private_cache copytrees ~/.cache/bob-cli (1.8 GB on athena), so a scratch-vault A/B spends minutes copying entries for other vaults before it measures anything. Seed only the namespaces of the vault in BOB_DIR, or skip seeding for a scratch vault. Workaround: point XDG_CACHE_HOME at an empty directory (the same three lanes then took 21 s).

[2026-12-22T18:20:00Z · bob-cli-134.1.2] bob capture and --dry-run now warn unresolved_block_link for block links typed in the draft whose note or block ID is absent from the settled result. All three messages, draft order, deduplication and the suggested fix work with mentions on or off, and dry runs match real captures.

Checks: fmt, clippy gate, docs-check, and package_check --no-verify pass. All 52 test binaries pass, run from one build in parallel shards rather than through a single `just check`: lib 10,815, cli 5,393, the other 50 binaries 989, plus doctests (none exist).

Latency on athena, tracked scratch vault of 3,364 notes, private caches, 40 runs, p95 before -> after: dry-run-plain 12.5 -> 11.1 ms (1139 bytes both); dry-run-link resolved 26.5 -> 26.1 ms (1604 bytes both); missing ID 12.3 -> 13.3 ms (1199 -> 1314 bytes); missing note 26.1 -> 25.4 ms (1196 -> 1314 bytes). Exact hits add no vault walk; a basename fallback uses one shared walk.

Note: block_ids_in_markdown skips quote lines, so the check uses its own ID scan that counts them, as the plan requires.

## Dependencies

- **Blocks:** [bob-cli-134.1.3](bob-cli-134.1.3.md) ◐ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-134.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.2/README.md) | [bob-cli-134.1.2](bob-cli-134.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`083ec00`](https://github.com/bobs-org/bob-cli/commit/083ec0079dcb01c8d721cc7339a82701f1d67128) | feat(capture): warn when a typed block link finds nothing | [bob-cli-134.1.2](bob-cli-134.1.2.md) | 2026-12-22 13:21:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-134.1.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-134.1.2/README.md

<!-- sase:referenced-by:end -->
