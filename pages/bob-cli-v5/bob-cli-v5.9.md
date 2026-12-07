# Bead: bob-cli-v5.9 — Track Card entry, post-apply track sync, and the Tracks cabinet ghost

[Bead Pages](../README.md) / [bob-cli-v5](README.md) / bob-cli-v5.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kn](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kn.md) · **Assignee:** `bob-cli-v5.9` · **Size:** medium
**Created:** 2026-12-06 14:46:14 EST · **Closed:** 2026-12-06 20:30:08 EST
**Plan:** [202612/subtrack\_schema\_card.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/subtrack_schema_card.md)

## Description

track_follow_through: land Track Card `=` on the track's own choice, request the album sync after outline-changing saves and undos with honest refresh states, follow open track pages that moved, add a render-time `＋ subtrack` ghost to the Tracks cabinet, and correct the Track Card glossary entry.

## Notes

[2026-12-07T01:30:08Z · bob-cli-v5.9] Implemented Track Card schema targeting, schema apply/undo track sync and moved-open-page follow-through with retry/status reporting, render-time subtrack add action, and tests. Verified npm run build, npm run build:check, 104 focused tests, git diff --check, successful bob-ledger-tools sync, and no remaining epic symbols.

## Dependencies

- **Blocks:** [bob-cli-v5.10](bob-cli-v5.10.md) ✓ · ⧖ 2026-12-06
- **Depends on:** [bob-cli-v5.8](bob-cli-v5.8.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-v5.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.9/README.md) | [bob-cli-v5.9](bob-cli-v5.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@2570b7e`](https://github.com/bobs-org/bob-plugins/commit/2570b7ecf189835a2ba9e160e5ad6afa12a9ca86) | feat(album): complete Track Card schema follow-through | [bob-cli-v5.9](bob-cli-v5.9.md) | 2026-12-06 20:31:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-v5.10][1] | Check track_follow_through landed work so acceptance does not redo it | 1 |
| read-by | [agent:bob-cli-v5.9][2] | Need the phase scope, notes, design file, and governing epic decisions before continuing this reserved phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-v5.9/README.md

<!-- sase:referenced-by:end -->
