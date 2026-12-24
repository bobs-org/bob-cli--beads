# Bead: bob-cli-15t.1 — Give returned agent work its own REVIEW lane

[Bead Pages](../README.md) / [bob-cli-15t](README.md) / bob-cli-15t.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15t.plan.md) · **Assignee:** `bob-cli-15t.1.land`
**Created:** 2026-12-24 11:17:31 EST · **Closed:** 2026-12-24 17:58:50 EST
**Plan:** [202612/needs\_review\_lane\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/needs_review_lane_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/needs_review_lane_1.md

<!-- sase:links:end -->

## Description

Tasks whose agent has come back appear in a REVIEW lane with their own badge between TODAY and PENDING (limit 8), their own row look, and their own dashboard section, while PENDING counts only work that is still moving. No task line is ever written to do it.

## Notes

[2026-12-24T22:58:50Z · bob-cli-15t.1.land] Verified the epic on bob-cli 6eaea565c plus this landing's fix, bob-plugins 074396e4, and chezmoi 3350bc3b.

CODE: read every epic commit. REVIEW is read from the agent note by the agent walk's one rule in both engines, and nothing writes a task line. The five plan decisions were honored. The vector file is byte-identical in both repositories. No phase has a NO COMMIT note, and there are no epic symbols.

CHECKS: sase tool run check passed (d5425b57229c86db5994f7c190d6ea32), and every docs-check gate passed. Plugins: validate 15/15; unit suite 14,456 pass, 0 fail, 9 skipped; the cargo-bound task-tags file 17/17; perf 66/66, which phase .3 had left red under load. The vault has exactly this plugin build. A real Obsidian on athena passed all 12 REVIEW row checks on the merged build, and I looked at light and dark screenshots of the badge row, Live Preview, Reading view, and Tasks lists.

LIVE VAULT, read-only: REVIEW 48 + PENDING 11 = 59, the PENDING count of the old installed bob; REVIEW equals agent_walk tasks, 48.

INTEGRATION: bob ready NOTE still called returned tasks pending (.1 note 1). Fixed in this landing: the "also here" line and also.review now split them, with tests and docs. The commits that landed meanwhile (vault-sync archive push, answers by root, Ctrl+O return, a capture test) need nothing from this lane. Applied the chezmoi commit on apollo.

FOLLOW-UPS: created bob-cli-16d (REVIEW group in ]s), bob-cli-16e (decay card skips REVIEW), bob-cli-16f (list behind the badge), and bob-cli-16g (bob query by function fails on the live vault). Added +1 evidence to known flakes bob-cli-w5, bob-cli-12q, bob-cli-10f, and bob-cli-141 instead of new tasks. None declined.

LEFT FOR BRYAN: paste the three dash.md edits (docs/dashboard.md, REVIEW section); install the new bob on apollo and check the Mac; athena already has a build with the lane. Not checked: the look on the Mac itself.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-15t.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.land/README.md) | [bob-cli-15t.1](bob-cli-15t.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`317e400`](https://github.com/bobs-org/bob-cli/commit/317e400e5553c9346acdb5d173d2e2e87816ebb7) | fix(ready)!: split returned tasks out of pending in \`bob ready NOTE\` | [bob-cli-15t.1](bob-cli-15t.1.md) | 2026-12-24 18:00:26 EST |
| bob-cli--plans | [`bob-cli--plans@fe6bdf3`](https://github.com/bobs-org/bob-cli--plans/commit/fe6bdf36e6d063d65392db1a4169ae3fac127b04) | chore(plans): mark the REVIEW lane plan done | [bob-cli-15t.1](bob-cli-15t.1.md) | 2026-12-24 18:01:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15t.1.1][1] | epic context | 1 |
| read-by | [agent:bob-cli-15t.1.3][2] | Parent epic notes | 1 |
| read-by | [agent:bob-cli-15t.1.5][3] | Need epic notes from earlier phases | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-15t.1.5/README.md

<!-- sase:referenced-by:end -->
