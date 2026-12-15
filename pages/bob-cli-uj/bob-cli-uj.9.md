# Bead: bob-cli-uj.9 — Track Card outline: crumbs, chapter contents, choice tree, real-Obsidian e2e

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.7r.final.w0` · **Assignee:** `bob-cli-uj.9` · **Size:** medium
**Created:** 2026-12-05 07:53:58 EST · **Closed:** 2026-12-05 12:51:10 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

card_outline: make the Track Card show the outline. Add clickable ancestor crumbs in the kicker, a sub-tab offset on the divider tile, the `here · in subtracks` dek, and a Records cabinet that nests sections. Add a Tracks cabinet choice tree with branch disclosure, a rail whose `↑` is the parent track, and quiet section styling in the body. Add a nested fixture to the real-Obsidian track e2e (light and dark, zero vault mutation).

## Notes

[2026-12-05T17:44:40Z · bob-cli-uk.1] Hand-off from bob-cli-uk (described album choices), for any rebase onto uk.1's contract:

1. RecordChoice gains `description: Option<String>`. Add `description: None` to any new struct literal when you rebase.
2. `description` is a sibling of `label` and `parent` in the choice mapping. The capture `detail` field keeps its exact uj.7 breadcrumb meaning.
3. Clearing a parent keeps every other key. An entry compacts to `key: label` only when `label` is its sole remaining key. This lands in uk.2 (update_ops).
4. `bob albums check` reports `album_choice_description_missing` warnings on every album until the backfill. They are not regressions for "no new findings" or zero-change proofs, and they never reach stored bytes.
5. No `description:` reaches the vault until uj.4 and uj.6 have finished their live-vault zero-change proofs, because backfill waits on stored_pages (uk.5), which waits on them. The blog's description write takes a separate guarded envelope from uj.12's outline write.
6. Capture breadcrumbs become visible in the Mac Record Card when uk.6 (mac_choice_list) lands. uj.12's acceptance should not block on that.

[2026-12-05T17:46:43Z · bob-cli-uj.9] PROPOSED FOLLOW-UP: Reconcile the existing generated docs drift so npm run docs:check passes; docs/reference/glossary.md and docs/develop/decisions.md are unmodified from base, while the docs lint passed.

[2026-12-05T17:46:50Z · bob-cli-uj.9] PROPOSED FOLLOW-UP: Run the nested real-Obsidian acceptance suite in light and dark on a host with Obsidian installed; this workspace has no Obsidian executable, and the offline fixture self-test passed.

[2026-12-05T17:51:10Z · bob-cli-uj.9] Implemented nested Track Card outline: clickable ancestor crumbs, parent rail, subtrack tab/dek, nested Records cabinet, Tracks choice tree, and quiet section styling; added nested fixture and acceptance coverage. Verified build, build:check, 49 Track Card tests, 17 cabinet tests, offline E2E self-test, diff check, and successful plugin sync. docs:check remains blocked by unchanged generated glossary/decision drift, and real Obsidian light/dark acceptance could not run because Obsidian is unavailable; both follow-ups are recorded.

## Dependencies

- **Blocks:** [bob-cli-uj.10](bob-cli-uj.10.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.4](bob-cli-uj.4.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uj.8](bob-cli-uj.8.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.7](../bob-cli-uk/bob-cli-uk.7.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.9/README.md) | [bob-cli-uj.9](bob-cli-uj.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@a1cc6bc`](https://github.com/bobs-org/bob-plugins/commit/a1cc6bcf077868d1e6bb24d6058e7966324beef9) | feat(track-cards): render nested album track outlines | [bob-cli-uj.9](bob-cli-uj.9.md) | 2026-12-05 12:52:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uj.10][1] | Need predecessor card_outline work to know what already landed in plugins | 1 |
| read-by | [agent:bob-cli-uj.9][2] | Final scope and notes check before closing the assigned phase | 2 |
| read-by | [agent:bob-cli-uj.land][3] | Need the child scope and notes | 1 |
| read-by | [agent:bob-cli-uk.7][4] | Gate check: Track Card outline must be closed before track_card | 1 |
| read-by | [agent:research.7y.cld][5] | Parent researching per-choice descriptions needs to know which in-flight subtrack phases touch Track Card, Album Card, and choice pickers | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.10/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.9/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uj.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-uk.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7y.cld/README.md

<!-- sase:referenced-by:end -->
