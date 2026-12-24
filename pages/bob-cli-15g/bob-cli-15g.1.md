# Bead: bob-cli-15g.1 — Launch SASE agents from Google Keep notes

[Bead Pages](../README.md) / [bob-cli-15g](README.md) / bob-cli-15g.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-15g.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-15g.plan.md) · **Assignee:** `bob-cli-15g.1.land`
**Created:** 2026-12-23 21:07:30 EST · **Closed:** 2026-12-24 08:05:16 EST
**Plan:** [202612/keep\_notes\_launch\_agents.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/keep_notes_launch_agents.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-15p][2] | Found by its phase bob-cli-15g.1.8; the epic fixed this case only for Keep import records |
| related | [bead:bob-cli-15q][3] | Found by its phase bob-cli-15g.1.9 while watching athena's cron jobs |
| related | [bead:bob-cli-15r][4] | Proposed by its phase bob-cli-15g.1.5; Keep sync makes these titles common |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/keep_notes_launch_agents.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15p/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15q/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-15r/README.md

<!-- sase:links:end -->

## Description

A Google Keep note tagged `#sase #+project` becomes one Bob task that launches one agent, the note's title shows what happened and when, and `bob gkeep pull` clears it without importing it again. `#+project` alone files a note in the right place.

## Notes

[2026-12-24T13:01:11Z · bob-cli-15g.1.land] Follow-ups triaged by the land agent. bob-cli-15h and bob-cli-139 are fixed by ada0801c9 and sase-bob a442db5 and get closed (proposed by .1.1). staged_note_index glob import (.1.3): already bob-cli-140, +1 added. KEEP ROUTE in the plugin TODO detector (.1.4): caused by this epic, so fixed here with shared vector TT41 and Ledger Tools 1.208.3. Link in the agent's bead title (.1.5): new bob-cli-15r. vault-sync stop on two different renames (.1.8): new bob-cli-15p. Nightly push race (.1.9): new bob-cli-15q. No proposal was declined.

[2026-12-24T13:05:16Z · bob-cli-15g.1.land] Verified against the plan and its five decisions by reading all seven bob-cli commits (ada0801c9 to f354f4a1e), sase-bob a442db5 and chezmoi 85af4462. All nine phases are done; none recorded NO COMMIT. Rollout rechecked: athena, apollo and the Mac run bob 0.10.0+241.gf354f4a, cronctl has athena in sync, the bob-gkeep-sync job exits 0, and gkeep.sync is off. Integration: the ten other bob-cli commits since the start need no change here. One gap this epic caused is fixed in the landing change: the Obsidian TODO detector now also skips KEEP ROUTE rows (shared vector TT41, Ledger Tools 1.208.3, deployed to the vault); TT41 fails on the old plugin. Checks on the final tree: sase tool run check d3716077d7d640f2e838448c6aab262b succeeded, just docs-check passed; bob-plugins unit (14,364), timing (66), validate and docs checks passed. Upstream 72f190ee6 landed after that check started and touches capture completion only. Follow-ups: 15h and 139 closed as fixed, +1 on bob-cli-140, new bob-cli-15p, 15q and 15r; none declined. No live Keep command was run. There is no symvision recipe in this repo and no epic symbols.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-15g.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.land/README.md) | [bob-cli-15g.1](bob-cli-15g.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f4ceee3`](https://github.com/bobs-org/bob-cli/commit/f4ceee3f8ac4c2ac7bf0bcbf501779f10a5bd0fb) | test(task-todos): share the Keep route warning case with the plugins | [bob-cli-15g.1](bob-cli-15g.1.md) | 2026-12-24 08:06:54 EST |
| bob-plugins | [`bob-plugins@da8191d`](https://github.com/bobs-org/bob-plugins/commit/da8191dede1b7c53e3c7bf4118a416a7f978ff4a) | fix(ledger-tools): stop counting TODOs in Bob's Keep route warnings | [bob-cli-15g.1](bob-cli-15g.1.md) | 2026-12-24 08:07:31 EST |
| bob-cli--plans | [`bob-cli--plans@8c4a67e`](https://github.com/bobs-org/bob-cli--plans/commit/8c4a67e19155e28af97bf130da197cb39b1e59d0) | chore(plans): mark the Keep notes agent plan done | [bob-cli-15g.1](bob-cli-15g.1.md) | 2026-12-24 08:08:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-15g.1.3][1] | Need sibling phase state and notes | 1 |
| read-by | [agent:bob-cli-15g.1.5][2] | Epic notes | 1 |
| read-by | [agent:bob-cli-15g.1.7][3] | Need epic notes and phase statuses | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.5/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-15g.1.7/README.md

<!-- sase:referenced-by:end -->
