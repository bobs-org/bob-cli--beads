# Bead: bob-cli-113.1 — YouTube URL grammar, policy, identity, and capture lane

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.1` · **Size:** medium
**Created:** 2026-12-19 06:52:24 EST · **Closed:** 2026-12-19 08:35:57 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

youtube-url-identity-routing: implement synchronous YouTubeLink parsing, exclusion policy, youtube:<ID> lookup, config, derived frontmatter/marker fields, and capture %l lane with latency bench.

## Notes

[2026-12-19T13:35:57Z · bob-cli-113.1] Implemented synchronous YouTube URL parsing, canonical identity and youtube:<ID> lookup, route policy/config/derived fields, and %l preview output plus a YouTube dry-run benchmark lane. Verified cargo check, 10 Rust unit tests, 2 CLI integration tests, 10 benchmark harness tests, formatting/diff checks, and matched A/B capture p95s; the video lane was 8% faster than the article reference lane. Epic symbols were empty.

## Dependencies

- **Blocks:** [bob-cli-113.2](bob-cli-113.2.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.1/README.md) | [bob-cli-113.1](bob-cli-113.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e4d3547`](https://github.com/bobs-org/bob-cli/commit/e4d354796b38b175083ace460d6aaa037811611f) | feat!: add YouTube URL identity and capture routing | [bob-cli-113.1](bob-cli-113.1.md) | 2026-12-19 08:38:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.4][1] | Check if bob-cli-113.1 already filed a PROPOSED FOLLOW-UP for BOB_YOUTUBE_API_KEY | 1 |
| read-by | [agent:bob-cli-113.1][2] | Confirm phase remainder and closeout requirements before closing | 3 |
| read-by | [agent:bob-cli-113.2][3] | Check phase 1 completed work | 1 |
| read-by | [agent:bob-cli-113.3][4] | Check if excluded_hosts_stay_tasks was already recorded in Phase 1 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-112.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md

<!-- sase:referenced-by:end -->
