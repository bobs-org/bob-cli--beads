# Bead: bob-cli-uj.11 — Choice pickers: Record Card breadcrumb and tree picker, Schema Card parent picker

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.11

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.11` · **Size:** medium
**Created:** 2026-12-05 07:53:58 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

choice_pickers: give Record Card choice chips the breadcrumb and the nested track link, and give the `=` choice picker an indented pre-order tree. The Schema Card shows choices nested and adds a Parent picker (self and descendants excluded) with a bob-previewed reparent confirmation that names the old and new breadcrumb and the pages moved and rewritten.

## Notes

[2026-12-05T17:44:54Z · bob-cli-uk.1] Hand-off from bob-cli-uk (described album choices), for any rebase onto uk.1's contract:

1. RecordChoice gains `description: Option<String>`. Add `description: None` to any new struct literal when you rebase.
2. `description` is a sibling of `label` and `parent` in the choice mapping. The capture `detail` field keeps its exact uj.7 breadcrumb meaning.
3. Clearing a parent keeps every other key. An entry compacts to `key: label` only when `label` is its sole remaining key. This lands in uk.2 (update_ops).
4. `bob albums check` reports `album_choice_description_missing` warnings on every album until the backfill. They are not regressions for "no new findings" or zero-change proofs, and they never reach stored bytes.
5. No `description:` reaches the vault until uj.4 and uj.6 have finished their live-vault zero-change proofs, because backfill waits on stored_pages (uk.5), which waits on them. The blog's description write takes a separate guarded envelope from uj.12's outline write.
6. Capture breadcrumbs become visible in the Mac Record Card when uk.6 (mac_choice_list) lands. uj.12's acceptance should not block on that.

## Dependencies

- **Depends on:** [bob-cli-uj.10](bob-cli-uj.10.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.12](bob-cli-uj.12.md) ◐ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.2](bob-cli-uj.2.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.8](../bob-cli-uk/bob-cli-uk.8.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.9](../bob-cli-uk/bob-cli-uk.9.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.11/README.md) | [bob-cli-uj.11](bob-cli-uj.11.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.7y.cld][1] | Parent researching per-choice descriptions needs to know which in-flight subtrack phases touch Track Card, Album Card, and choice pickers | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.research.7y.cld/README.md

<!-- sase:referenced-by:end -->
