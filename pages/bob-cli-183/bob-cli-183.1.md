# Bead: bob-cli-183.1 — Every task an agent picks up lands in today's note

[Bead Pages](../README.md) / [bob-cli-183](README.md) / bob-cli-183.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-183.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-183.plan.md) · **Assignee:** `bob-cli-183.1.land`
**Created:** 2026-12-26 16:16:10 EST · **Closed:** 2026-12-27 06:36:19 EST
**Plan:** [202612/agent\_task\_today\_links\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_task_today_links_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_task_today_links_1.md

<!-- sase:links:end -->

## Description

When Bryan hands a task to an agent, today's daily note gets that task's link without a second gesture, whichever surface launched the agent. Capture never writes `#agent` on a task that has no block ID or still sits in an inbox; it asks for what is missing.

## Notes

[2026-12-27T11:36:19Z · bob-cli-183.1.land] Verified the epic against its plan, the four reviewer decisions, the source and every commit in bob-cli, bob-plugins (327dfce3) and bob-mac-capture (8ca55d24).

Checked by the lander:
- Ran the built bob in a throwaway vault. A missing home and name is refused with the finished command, and nothing is written. New and existing tasks link under their type. A future-dated task keeps its date and gets no link. A removed link stays removed. An inbox task is moved, tagged and linked in one write, and keeping it there is refused.
- `sase tool run check` passed (run c238d11e5dc4ec855f9215b33c3c367c), and so did `just docs-check`.
- CI: Linux is green on 735ed67b8, and Mac Capture's run 52092876543 is green. bob-cli's macOS workflow was red before the epic and after it, on one test only, which bob-cli-14e tracks. Its run for 735ed67b8 was still going.
- The deployed bob-ledger-tools 1.227.0 and bob-navigation-hotkeys 2.145.0 are identical to master. The bob installed on athena has `bob agents today`.
- No NO COMMIT notes and no epic-symbol entries. This repository has no symvision recipe.

Integration: only 32af21da7 (docs) landed in bob-cli beside the epic after its first commit, and nothing in the other two repositories. Agent wait labels (f70364193, c07e05304) landed while phase 1 ran. A task that "starts after" another is not Blocked (decisions:agents-wait-on-their-tag), so tagging it links it now and its agent still waits. That was already the behavior; this landing adds the missing test and a line in docs/agents.md. It answers bob-cli-183.1.1 note 2, so no task was filed for it.

Follow-ups:
- New: bob-cli-18n (relative paths leave a stale link after an inbox move, from .3), bob-cli-18o (accented letters in suggested IDs, .4), bob-cli-18p (snapshot keep flake, .1), bob-cli-18q (athena's live Bob config is still test JSON, .6 and .7), bob-cli-18r (VoiceOver text tests, .5).
- Already tracked, +1 added: bob-cli-13t (bench_capture copies the whole cache, .3), bob-cli-142 (Tags footer hint, .6), bob-cli-16x (Mac clip flake, .5), bob-cli-hr (ref_library flake, .1).
- None was caused by this epic.

Left for Bryan: a real Keep note through to a pickup, and the Mac card by hand (steps 1 to 3 of "How you check it").

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-183.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.land/README.md) | [bob-cli-183.1](bob-cli-183.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`fd85b2e`](https://github.com/bobs-org/bob-cli/commit/fd85b2ec5431660fe32c6c73883d1763cbb99dd5) | test(capture): cover tagging a task whose agent waits for another | [bob-cli-183.1](bob-cli-183.1.md) | 2026-12-27 06:39:13 EST |
| bob-cli--plans | [`bob-cli--plans@872de29`](https://github.com/bobs-org/bob-cli--plans/commit/872de29bec6e9de60d108760499362c7314103c2) | chore(plans): mark the agent task today links plan done | [bob-cli-183.1](bob-cli-183.1.md) | 2026-12-27 06:39:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-183.1.1][1] | Need epic context and notes | 1 |
| read-by | [agent:bob-cli-183.1.3][2] | Epic notes and context for capture_link phase | 1 |
| read-by | [agent:bob-cli-183.1.4][3] | Epic notes | 1 |
| read-by | [agent:bob-cli-183.1.6][4] | Need epic state and earlier phase notes | 2 |
| read-by | [agent:bob-cli-183.1.7][5] | Sibling phase notes and epic state for the finish phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.4/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-183.1.7/README.md

<!-- sase:referenced-by:end -->
