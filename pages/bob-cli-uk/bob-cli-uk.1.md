# Bead: bob-cli-uk.1 — bob-cli contract: parse, warn, fingerprint, report, and advertise descriptions

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.1` · **Size:** medium
**Created:** 2026-12-05 12:35:00 EST · **Closed:** 2026-12-05 13:50:13 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

contract: parse choice and field `description`, add the three warning families, keep undescribed fingerprints byte-stable, add JSON keys and the `album_choice_descriptions_v1` capability, document the writing guide, and record the coordination edges and notes on bob-cli-uj.

## Notes

[2026-12-05T18:49:57Z · bob-cli-uk.1] PROPOSED FOLLOW-UP: Host pandoc 3.1.3 rejects commonmark_x+alerts (`The extension alerts is not supported for commonmark_x`) — just check left 23 lib + 1 CLI recatalog failure in highlights_ref/callouts, meet_route, diagrams, note_snapshot, and ref_library attach; those sources are unchanged vs 25180b1d and the same failure is already noted on bob-cli-uj.1/uj.2/uj.4/uj.5.

[2026-12-05T18:50:13Z · bob-cli-uk.1] Contract landed: parser accepts field/choice description (NUL sentinel for invalid), three warning families, undescribed SCHEMA fingerprint pinned sha256:e3dd827af81199e7b11972cef7a4b58755ce0701e6ee773551b8baa6461540a2, additive schema_json + album_choice_descriptions_v1, docs writing guide, uj coordination edges. Isolation CLI now allows missing-description on healthy neighbours. just docs-check passed; live ~/bob albums sync -d unchanged with 17 missing-description warnings. just check: fmt+clippy green; remaining 23 lib + 1 recatalog CLI failures are host pandoc 3.1.3 alerts on unmodified sources (PROPOSED FOLLOW-UP).

## Dependencies

- **Blocks:** [bob-cli-uk.2](bob-cli-uk.2.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.3](bob-cli-uk.3.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.4](bob-cli-uk.4.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.5](bob-cli-uk.5.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.1/README.md) | [bob-cli-uk.1](bob-cli-uk.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3f839e7`](https://github.com/bobs-org/bob-cli/commit/3f839e72467ecdb712b5ef04d2e1b141f616263e) | feat(albums): parse and report choice and field descriptions | [bob-cli-uk.1](bob-cli-uk.1.md) | 2026-12-05 13:51:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uk.1][1] | Need current status, notes, and whether earlier remainder remains before closing | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.1/README.md

<!-- sase:referenced-by:end -->
