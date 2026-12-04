# Bead: bob-cli-uc.1 — Honest stored header and additive track report fields (bob-cli)

[Bead Pages](../README.md) / [bob-cli-uc](README.md) / bob-cli-uc.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ju](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ju.md) · **Assignee:** `bob-cli-uc.1` · **Size:** medium
**Created:** 2026-12-04 06:15:18 EST · **Closed:** 2026-12-04 06:46:49 EST
**Plan:** [202612/track\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/track_card.md)

## Description

track-bytes: put the tally alone on the stored `[!track]` title line, move the membership sentence into the callout body, add `latest` and `breakdown` to each `tracks.items[]` report entry, keep TRACK_VERSION 1 so old pages classify stale and regenerate, and update goldens and docs/records.md.

## Notes

[2026-12-04T11:46:49Z · bob-cli-uc.1] Separated the stored track tally from its membership sentence, added latest and status breakdown report fields, and updated goldens and records docs. Verified legacy v1 pages classify stale and sync rewrites them; targeted track tests passed, just lint, just check, and just docs-check passed.

## Dependencies

- **Blocks:** [bob-cli-uc.3](bob-cli-uc.3.md) ✓ · ⧖ 2026-12-04

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-uc.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.1/README.md) | [bob-cli-uc.1](bob-cli-uc.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e05de38`](https://github.com/bobs-org/bob-cli/commit/e05de38ae8b5673e2054adad77c681c9a8e8beab) | feat(albums): report track summaries and clarify stored header | [bob-cli-uc.1](bob-cli-uc.1.md) | 2026-12-04 06:48:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uc.1][1] | Need the phase scope, prior notes, decisions, and design file before implementation | 1 |
| read-by | [agent:bob-cli-uc.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uc.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-uc.land.md

<!-- sase:referenced-by:end -->
