# Bead: bob-cli-uj.3 — Subtrack pages: nested paths, sibling rings, inclusive membership, JSON

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.3` · **Size:** medium
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 10:53:48 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

subtrack_pages: write each subtrack at `<album>/tracks/<field>/<ancestors…>/<key>.md` with a parent-track `parent:`, `track_parent:`, and an ancestor alias. Give each page a sibling-ring walk line whose `↑` names the parent. Make membership and counts inclusive while keeping a direct count. Move reparented pages in the same transaction (directories they empty are pruned). Add the additive `tracks` JSON fields and the `album_subtracks_v1` capability. Prove flat albums are byte-identical.

## Notes

[2026-12-05T15:53:48Z · bob-cli-uj.3] subtrack_pages done: nested track_path with ancestors, inclusive membership with direct_members, pre-order items, frontmatter parent/track_parent/ancestor alias, sibling-ring walk with parent hub, JSON parent/depth/ancestors/children/direct/subtracks plus album_subtracks_v1. Tests: flat goldens unchanged (byte-identical), nested membership/preorder, frontmatter/ring, plan moves (create+delete), hand-edited orphan, repeated-sync no-op, nested ref resolve, docs-check passed, live-vault sync -d zero changes (ok True, 0 changes, ~2.1s elapsed)

## Dependencies

- **Depends on:** [bob-cli-uj.1](bob-cli-uj.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.4](bob-cli-uj.4.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.8](bob-cli-uj.8.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.3/README.md) | [bob-cli-uj.3](bob-cli-uj.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`00cf41b`](https://github.com/bobs-org/bob-cli/commit/00cf41b14372afd2df6943064f3e7c7b6c1d4aa3) | feat(albums): write subtracks at nested paths with sibling rings and inclusive JSON | [bob-cli-uj.3](bob-cli-uj.3.md) | 2026-12-05 10:55:04 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-uj.4][2] | Need subtrack_pages recorded sync budget and landed work for chapter_pages to build on | 1 |
| read-by | [agent:bob-cli-uj.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
