# Bead: bob-cli-113.2 — Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.2` · **Size:** medium
**Created:** 2026-12-19 06:52:25 EST · **Closed:** 2026-12-19 10:32:16 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

youtube-metadata-dossier-render: build 4-tier metadata/chapter/poster extraction, Short Poster and Long-Form Dossier PDF templates, and write-once video.json source-store persistence.

## Notes

[2026-12-19T15:32:16Z · bob-cli-113.2] Phase 2 landed: 4-tier YouTube ladder (oEmbed floor fail-closed; shorts probe; ytInitialData watch page incl. LOGIN_REQUIRED tolerance; Data API v3; poster cascade to assets/thumb.jpg), Short Poster + Long-Form Dossier templates with fixtures, write-once video.json store with doctor/overwrite/attach wiring. Verified: 15 youtube + 10 source_store + 25 web_source/doctor/attach + 226 overwrite/recatalog/create lib tests green; cargo fmt + clippy clean; adapter self-test green incl. browser-backed mutool checks (short 1 page, longform 4 chapter ?t= URI annotations). Epic symbols empty.

## Dependencies

- **Depends on:** [bob-cli-113.1](bob-cli-113.1.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [bob-cli-113.3](bob-cli-113.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.2/README.md) | [bob-cli-113.2](bob-cli-113.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`ae07da5`](https://github.com/bobs-org/bob-cli/commit/ae07da57b8cc55ef2c62b17c357792d6b51b2c6a) | feat(youtube): bot-gate-resilient metadata ladder, PDF dossiers, and video.json store | [bob-cli-113.2](bob-cli-113.2.md) | 2026-12-19 10:33:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-113.2][1] | Need the phase scope and design file | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.2/README.md

<!-- sase:referenced-by:end -->
