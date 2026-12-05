# Bead: bob-cli-uj.1 — Choice outline: parse \`{label, parent}\`, derive one canonical tree, hold bad outlines

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.1` · **Size:** medium
**Created:** 2026-12-05 07:53:57 EST · **Closed:** 2026-12-05 09:34:27 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

choice_outline: in bob-cli, accept the mapping-form choice `key: {label, parent}` in the shared schema parser, add the `ChoiceOutline` helper (iterative pre-order DFS, ancestors, depth, children, every invalid case), emit `album_choice_parent_invalid` and hold that field's tracks without deleting anything, extend track-key path safety, keep flat fingerprints byte-stable, and expose `parent` in schema JSON.

## Notes

[2026-12-05T14:34:14Z · bob-cli-uj.1] PROPOSED FOLLOW-UP: full workspace check shows 23 lib + 1 cli failures in highlights_ref/ref_library from pandoc alerts extension unsupported for commonmark_x (environmental, unrelated to choice_outline changes)

[2026-12-05T14:34:27Z · bob-cli-uj.1] choice_outline done: mapping-form parent parsing, ChoiceOutline pre-order DFS with all invalid cases, album_choice_parent_invalid findings, .md path safety with unsafe ancestors, per-field held sync, flat fingerprint stable, schema_json parent, docs paragraph; lib outline/schema/tracks tests pass, albums CLI tests pass; full workspace failures are pre-existing pandoc environmental (noted as follow-up)

## Dependencies

- **Blocks:** [bob-cli-uj.2](bob-cli-uj.2.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.3](bob-cli-uj.3.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.5](bob-cli-uj.5.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.7](bob-cli-uj.7.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.1/README.md) | [bob-cli-uj.1](bob-cli-uj.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`475d3ca`](https://github.com/bobs-org/bob-cli/commit/475d3ca262f1e07f8b34cdaef7528cf3e9c6bec4) | feat(records): add choice outline hierarchy with parent validation | [bob-cli-uj.1](bob-cli-uj.1.md) | 2026-12-05 09:35:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-uj.7][2] | Need dependency status | 1 |
| read-by | [agent:bob-cli-uj.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.7/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-uj.land.md

<!-- sase:referenced-by:end -->
