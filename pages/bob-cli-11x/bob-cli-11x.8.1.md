# Bead: bob-cli-11x.8.1 — Dependencies and relations on project-note task bullets

[Bead Pages](../README.md) / [bob-cli-11x.8](bob-cli-11x.8.md) / bob-cli-11x.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.md) · **Assignee:** `bob-cli-11x.8.1.land`
**Created:** 2026-12-21 18:48:29 EST · **Closed:** 2026-12-22 06:08:07 EST
**Plan:** [202612/project\_bullet\_relationships.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/project_bullet_relationships.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/project_bullet_relationships.md

<!-- sase:links:end -->

## Description

Project tasks can depend on, block or relate to vault tasks and tasks in the same capture. The picker, parse result, preview and atomic write agree on the exact task, and blocked residents stay out of today's Pomodoros.

## Notes

[2026-12-22T10:48:52Z · bob-cli-11x.8.1.land] LANDING REVIEW at 70f7281d6 (steps 1-2). All six phases and commits e94d406ed, 7b06d7950, 9e69e9101, d160f5b69, 53dada3ff and 70f7281d6 were read against the plan and its decisions; no phase reported NO COMMIT. Verified on that tree: cargo fmt, clippy with the justfile gates, 10,778 lib tests, 5,381 CLI tests, 989 tests in the other binaries plus doctests, and just docs-check, all passing. These were run as the separate parts of just check. The plan's example saves as specified. No refusal gate or epic symbol is left. p95 of the plan's example is 120 ms on a 274-note vault, inside the 150 ms budget; phase 6 had measured 166 ms.

INTEGRATION: the 15 other commits since e94d406ed need no change. 71bbc36b2 (no draft rows in Closed scope) and d68ca2105 (new sections) share code with the epic, are already combined, and pass their tests. Bob Mac Capture at 64eb0e17 accepts the new picker rows and edits.

REMAINING EPIC WORK, one item: the terminal preview of a new project prints its relationship lines without naming the task each belongs to (proposed by .6 note 3 and .5 note 1). The epic caused it, because a capture used to have one owner. It is planned as the landing tale.

FOLLOW-UP TRIAGE:
- .1 note 1, agent tests red: declined, fixed by 6ba5590dd; the suite is green.
- .1 note 2 and .2 note 3, docs-check red: declined, it passes now.
- .2 note 2, tasks below the cursor disabled: declined, fixed by 70f7281d6; checked against the pre-epic build.
- .3 note 2, a deferred link raises ^prj: declined, fixed by d160f5b69; checked against the pre-epic build.
- .3 note 3, .5 note 6 and .6 note 4, slow edges and preview budget: bob-cli-12j. Ordinary items are affected too.
- .4 notes 2 and 3, blocked parent drops :id links silently: bob-cli-12k. Same before the epic.
- .5 note 3, debug panic: declined, not reproduced. The reported draft with 4 vault layouts and 10,115 random debug dry runs gave no panic.
- .5 note 4, merges both ways refused: bob-cli-12l. Same before the epic.
- .5 note 5, existing task cannot reference a later draft task: noted on bob-cli-11x, whose forward references cause it.
- .6 notes 1 and 2, unrouted trailing ^id: noted on bob-cli-11x, whose blank-line IDs cause it.
- Found while landing: the Mac preview card has the same missing owner; noted on bob-cli-11x, because this epic planned no Mac changes.

[2026-12-22T11:08:07Z · bob-cli-11x.8.1.land--code] Landing tale plan:202612/name_project_preview_owners.md done. The landing review and the outcome of every proposed follow-up are in this epic's LANDING REVIEW note (#1). The filed tasks are bob-cli-12j, bob-cli-12k and bob-cli-12l.

The terminal preview of a new project now names the owning task on every relationship line: & and * lines, ~ and ~~ lines, and the relabeled, unchanged, already-tied and replaced-link lines. Owners that share a title also show their block ID. For every other capture only ~~ lines changed: they now quote the source task, also when the link is relabeled or unchanged.

Verified on the changed tree:
- just check, run as its parts side by side: cargo fmt --check, clippy with the justfile gates, and the unit, cli and integration lanes of tools/ci/lanes.py. All exit 0; 17,152 tests passed, 0 failed, 6 ignored.
- just docs-check: all implemented gates passed.
- Old and new binaries compared on 28 drafts, dry and live: JSON output byte-identical, and ordinary &, * and ~ lines unchanged.
- sase bead epic-symbols lists nothing, and the justfile has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.1.land.md) | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2bd48e3`](https://github.com/bobs-org/bob-cli/commit/2bd48e365ecf257849a51ce817e213e47a4e6ee7) | feat(capture): name the task on each relationship line of a project | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2026-12-22 06:09:23 EST |
| bob-cli--plans | [`bob-cli--plans@49007e4`](https://github.com/bobs-org/bob-cli--plans/commit/49007e489d99375315cc2f3c57f7aa8931ceb00e) | chore(plans): mark the project bullet relationships epic done | [bob-cli-11x.8.1](bob-cli-11x.8.1.md) | 2026-12-22 06:10:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-11x.8.1.1][1] | Need the parent epic's decisions | 1 |
| read-by | [agent:bob-cli-11x.8.1.2][2] | Need epic decisions and notes | 1 |
| read-by | [agent:bob-cli-11x.8.1.3][3] | Need epic decisions | 1 |
| read-by | [agent:bob-cli-11x.8.1.4][4] | Epic decisions | 1 |
| read-by | [agent:bob-cli-11x.8.1.5][5] | Epic DECISIONS and notes governing this phase | 1 |
| read-by | [agent:bob-cli-11x.8.1.6][6] | Need epic decisions and phase notes | 1 |
| read-by | [agent:bob-cli-11x.8.1.land--code][7] | Finish the epic per approved tale plan | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.6/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-11x.8.1.land.md

<!-- sase:referenced-by:end -->
