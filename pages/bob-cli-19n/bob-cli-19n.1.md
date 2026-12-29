# Bead: bob-cli-19n.1 — Show each machine's free agent room in the menu bar and Obsidian

[Bead Pages](../README.md) / [bob-cli-19n](README.md) / bob-cli-19n.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19n.plan.md) · **Assignee:** `bob-cli-19n.1.land`
**Created:** 2026-12-28 15:50:51 EST · **Closed:** 2026-12-29 11:59:46 EST
**Plan:** [202612/machine\_capacity\_glance.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/machine_capacity_glance.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/machine_capacity_glance.md

<!-- sase:links:end -->

## Description

Bryan can see at a glance how many more agents athena, apollo and the Mac can each start now, in the Mac menu bar, in the Obsidian footer, and in the menus where he picks a machine. A number that cannot be trusted never looks like room or like zero.

## Notes

[2026-12-29T16:59:46Z · bob-cli-19n.1.land] Landed. All 11 phases are closed and I checked them against source, not only their notes.

LIVE (2026-12-29, from the Mac): bob agents capacity, the menu bar item (build f197abb1) and the Obsidian footer (Ledger Tools 1.232.0, then 1.233.0, rightmost item) showed the same rows, and they matched sase agent load on athena, apollo and the Mac. With a scratch config that points apollo at a dead address, only apollo turned to "–" (2.0 s refresh). With an earlier good reading it kept that number at 170 s and turned to "–" at 185 s. No surface showed it as 0.

EVIDENCE ON THE BEADS: benchmark tables on 19n.1.7, rendered images and macOS runs on 19n.1.8 and 19n.1.9, login probes on 19n.1.2 (NO COMMIT was right: that phase only observed), one-hour memory readings on 19n.1.6. Apollo's configured limit is 10; the override of 5 is still in place and is Bryan's to clear.

CHECKS: just check passed (18,838 tests) at 78fd7e28d plus the two decision records. An earlier run failed on two timing flakes; both passed alone. Docs gates passed. Plugin capacity, footer and Task Card tests passed. Linux CI is green at 24a0c6e2b. No epic symbols. bob-cli has no symvision recipe.

DECISIONS: honored as chosen (login, room, no warnings). Added the two authorized records, capacity-glance-shows-room and bob-reads-capacity-from-the-gateway.

INTEGRATION: reviewed what landed in all six repos since the epic began. Only bob-plugins 5873e469 (renamed machines keep old names) touches this; it resolves an old name to the row's name before the capacity lookup, so nothing had to change. The red sase Master Gate (TUI import size) and the red bob-cli macOS unit test both failed before this epic's commits.

FOLLOW-UPS filed: 1a6 (GIT_EDITOR=false breaks rebase --continue), 1a7 (boot-time test), 1a8 (disk reaper stopped by gpg-agent), 1a9 (sase-core clippy on Rust 1.95), 1aa (false escalation fallback), 1ab (Refs capability flake), 1ac (admission flake), 1ad (disk and paused-dispatch warnings), 1ae (%sase:auto), 1af (task merge parity flake, found while landing).
Declined as new because they were already tracked, +1 added: jn, ve (19n.1.3), 11l (19n.1.4), ok (sigint case, 19n.1.8), w5, pg, 18x, p5 (19n.1.10), 10f, 12q (19n.1.11). Also +1 on 11i, 14e and gz, seen while landing. 171 already had this epic's +1.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19n.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.land/README.md) | [bob-cli-19n.1](bob-cli-19n.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f5c0020`](https://github.com/bobs-org/bob-cli/commit/f5c002069e5f42433210911d862521e9d9e615d2) | docs(memory): record what the capacity glance shows and where bob reads it | [bob-cli-19n.1](bob-cli-19n.1.md) | 2026-12-29 12:02:53 EST |
| bob-cli--plans | [`bob-cli--plans@44c49e3`](https://github.com/bobs-org/bob-cli--plans/commit/44c49e3ba85feedd909edbbc148bbb32ea09e53e) | docs(plans): mark the machine capacity glance plan done | [bob-cli-19n.1](bob-cli-19n.1.md) | 2026-12-29 12:03:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19n.1.11][1] | Read parent epic bead as required by epic rules | 1 |
| read-by | [agent:bob-cli-19n.1.3][2] | Check parent epic notes and siblings | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.11/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19n.1.3/README.md

<!-- sase:referenced-by:end -->
