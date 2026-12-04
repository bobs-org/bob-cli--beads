# Bead: bob-cli-tz.4 — Track render: the Markdown emitter, digest, and state classifier

[Bead Pages](../README.md) / [bob-cli-tz](README.md) / bob-cli-tz.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7g.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7g.final.w0.md) · **Assignee:** `bob-cli-tz.4` · **Size:** medium
**Created:** 2026-12-03 16:29:58 EST · **Closed:** 2026-12-03 19:00:24 EST
**Plan:** [202612/album\_tracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_tracks.md)

## Description

track_render: render one track's exact bytes (frontmatter, walk ring line, `[!track]` callout, one H2 per record with meta line, featured callout, and demoted chrome-free body, trailer digest), classify an existing file as current, missing, stale, edited, or orphan, and pin it all with golden and property tests.

## Notes

[2026-12-04T00:00:24Z · bob-cli-tz.4] Implemented deterministic album track Markdown rendering, ownership classification, fixtures/goldens, and the Album tracks docs section. Verified 209 album Rust tests, rustfmt check, docs-check (all gates; 449 passed, 1 skipped), and git diff --check; epic-symbol check reported no leftovers.

## Dependencies

- **Depends on:** [bob-cli-tz.2](bob-cli-tz.2.md) ✓ · ⧖ 2026-12-03
- **Blocks:** [bob-cli-tz.6](bob-cli-tz.6.md) ✓ · ⧖ 2026-12-03

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-tz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.4/README.md) | [bob-cli-tz.4](bob-cli-tz.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f418a5b`](https://github.com/bobs-org/bob-cli/commit/f418a5b9f4abcd866fa45b75be3a11ba05116a96) | feat(albums): render and classify track projections | [bob-cli-tz.4](bob-cli-tz.4.md) | 2026-12-03 19:01:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-tz.4][1] | Need the phase scope, notes, and design file before continuing prior work | 2 |
| read-by | [agent:bob-cli-tz.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-tz.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-tz.land.md

<!-- sase:referenced-by:end -->
