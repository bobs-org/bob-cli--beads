# Bead: bob-cli-106 — Task Card Tags stage for the %o tag catalog

[Bead Pages](../README.md) / bob-cli-106

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6z.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6z.plan.md) · **Assignee:** `bob-cli-106.land`
**Created:** 2026-12-16 12:30:30 EST · **Closed:** 2026-12-16 17:13:03 EST
**Plan:** [202612/task\_card\_tags.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_card_tags.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_tags.md

<!-- sase:links:end -->

## Description

From any Task Card, Bryan can add and remove one or more tags from the same closed catalog `%o:` uses. He stages the toggles and commits them with one Enter, which makes one write, one undo, and one notice. Group swaps behave like radio buttons, and tags owned by other writers refuse. The stage shows a byte-exact preview of the line, and shared vectors pin its bytes to capture's.

## Notes

[2026-12-16T21:39:45Z · bob-cli-106.land] Land triage (bob-cli-106.land): (1) bob-cli-106.3 PROPOSED FOLLOW-UP decisions.md generated drift: declined, no task. Already resolved by 702041dc0 (106.5 republished docs/develop/decisions.md after 106.2 added the decision strand); just docs-check passes. (2) bob-cli-106.5 PROPOSED FOLLOW-UP Next [*]/Blocked [?] markers: CAUSED BY THE EPIC, not a task. Both twins (Rust checkbox_prefix, JS taskTagsCheckboxPrefix) accept only ' ' x X / - !, so apply returns unfamiliar_layout on Next/Blocked lines. That breaks hide_on_next=yes, and the new recurring close planner (8f8412d15) spawns future occurrences as [?]. Planned as a lander tale. (3) bob-cli-106.7 PROPOSED FOLLOW-UP decision record: declined, already done. decisions:task-card-tags-toggle-catalog landed in 1a8d76150 and was published in 702041dc0. (4) 106.7 deferred vault sync: DONE by the lander. 104.7 landed as a46941fc but was rebased, so no commit held the stamped WS-12 bundle. Verified the deployed main.js/styles.css were a strict subset of origin/master (only the 4 lines cb4c3d13 replaced differ, and 104.7's twin delta is on master), then ran bob plugins sync -p bob-navigation-hotkeys -F per deployment.md (deployed bytes in no commit; clean commit contains their work). Stamp is now clean 62d37d52; backup in plugin-backups/20261216-162521. (5) Lander fix: a1b3c963c pushed docs/reference/configuration.md to 6003 words (cap 6000), failing docs-check. Trimmed 4 prose words; docs-check passes. No NO COMMIT notes; no epic-symbols.

[2026-12-16T22:13:03Z · bob-cli-106.land] Verified all eight phases against code and the landing commits (bob-cli 1a8d76150, c7e885915, 702041dc0, a1b3c963c; bob-plugins e0a4ba5e, 89983f41, cd471020, e98c3931, cb4c3d13). Follow-up triage is already noted on this epic. The land agent's vault sync for bob-navigation-hotkeys and the configuration.md budget trim stand. This tale accepts Next [*] and Blocked [?] in the Rust contract and JS twin; cargo test --lib task_line_tags, just check, the plugin tag suites (including canonical vector cmp), and bob plugins sync all passed. This repository has no just symvision recipe. No leftover --epic-symbol entries.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-106.1](bob-cli-106.1.md) | bob tags catalog report and capture placement doc fix | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-106.2](bob-cli-106.2.md) | task\_line\_tags Rust line contract and shared vectors | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-106.3](bob-cli-106.3.md) | Ledger Tools api.taskTags catalog cache and clock resolver | ✓ closed | small | 2026-12-16 | 1 | 1 |
| [bob-cli-106.4](bob-cli-106.4.md) | JS twin of the line contract in navigation hotkeys | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-106.5](bob-cli-106.5.md) | Pure Tags stage model | ✓ closed | medium | 2026-12-16 | 1 | 2 |
| [bob-cli-106.6](bob-cli-106.6.md) | Guarded tag commit and walk settlement | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-106.7](bob-cli-106.7.md) | Tags row, key, stage UI, and plugin docs | ✓ closed | medium | 2026-12-16 | 1 | 1 |
| [bob-cli-106.8](bob-cli-106.8.md) | Point capture's existing-task tag refusals at the card | ✓ closed | small | 2026-12-16 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-106: Task Card Tags stage for the %o tag catalog [closed]"]
    n1["bob-cli-106.1: bob tags catalog report and capture placement doc fix [closed]"]
    n2["bob-cli-106.2: task_line_tags Rust line contract and shared vectors [closed]"]
    n3["bob-cli-106.3: Ledger Tools api.taskTags catalog cache and clock resolver [closed]"]
    n4["bob-cli-106.4: JS twin of the line contract in navigation hotkeys [closed]"]
    n5["bob-cli-106.5: Pure Tags stage model [closed]"]
    n6["bob-cli-106.6: Guarded tag commit and walk settlement [closed]"]
    n7["bob-cli-106.7: Tags row, key, stage UI, and plugin docs [closed]"]
    n8["bob-cli-106.8: Point capture's existing-task tag refusals at the card [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n1 -.-> n5
    n2 -.-> n4
    n3 -.-> n7
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-106.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.1/README.md) | [bob-cli-106.1](bob-cli-106.1.md) | 1 |
| [bbugyi200.athena.bob-cli-106.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.2/README.md) | [bob-cli-106.2](bob-cli-106.2.md) | 1 |
| [bbugyi200.athena.bob-cli-106.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.3/README.md) | [bob-cli-106.3](bob-cli-106.3.md) | 1 |
| [bbugyi200.athena.bob-cli-106.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.4/README.md) | [bob-cli-106.4](bob-cli-106.4.md) | 1 |
| [bbugyi200.athena.bob-cli-106.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.5/README.md) | [bob-cli-106.5](bob-cli-106.5.md) | 2 |
| [bbugyi200.athena.bob-cli-106.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.6/README.md) | [bob-cli-106.6](bob-cli-106.6.md) | 1 |
| [bbugyi200.athena.bob-cli-106.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.7.md) | [bob-cli-106.7](bob-cli-106.7.md) | 1 |
| [bbugyi200.athena.bob-cli-106.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.8/README.md) | [bob-cli-106.8](bob-cli-106.8.md) | 1 |
| [bbugyi200.athena.bob-cli-106.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md) | [bob-cli-106](README.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`1a8d761`](https://github.com/bobs-org/bob-cli/commit/1a8d76150e3b2c1ae0dc2b90e899039498e5c149) | feat(tasks): add task-line tag contract | [bob-cli-106.2](bob-cli-106.2.md) | 2026-12-16 13:17:39 EST |
| bob-cli | [`c7e8859`](https://github.com/bobs-org/bob-cli/commit/c7e885915b399f802a624f6cde9355250933d3c3) | feat(tags): add bob tags catalog report | [bob-cli-106.1](bob-cli-106.1.md) | 2026-12-16 13:36:29 EST |
| bob-plugins | [`bob-plugins@e0a4ba5`](https://github.com/bobs-org/bob-plugins/commit/e0a4ba5ed47cda7c8387090a75c1097d2e794915) | feat(bob-navigation-hotkeys): add JS twin of task\_line\_tags with copy-parity tests | [bob-cli-106.4](bob-cli-106.4.md) | 2026-12-16 13:42:11 EST |
| bob-plugins | [`bob-plugins@89983f4`](https://github.com/bobs-org/bob-plugins/commit/89983f4113a603150e80238657da885d90801373) | feat(ledger-tools): add api.taskTags catalog cache and clock resolver | [bob-cli-106.3](bob-cli-106.3.md) | 2026-12-16 14:11:32 EST |
| bob-cli | [`702041d`](https://github.com/bobs-org/bob-cli/commit/702041dc0cfde4fa409d5c2382c82b3c4c39a38d) | docs(decisions): publish task card tags decision | [bob-cli-106.5](bob-cli-106.5.md) | 2026-12-16 14:39:55 EST |
| bob-plugins | [`bob-plugins@cd47102`](https://github.com/bobs-org/bob-plugins/commit/cd4710202fe27352a3a21de2124ca3a5aaef9194) | feat(navigation): add task card tags stage model | [bob-cli-106.5](bob-cli-106.5.md) | 2026-12-16 14:40:35 EST |
| bob-plugins | [`bob-plugins@e98c393`](https://github.com/bobs-org/bob-plugins/commit/e98c3931be6f086afe0b1bb73fd055b54631ea54) | feat(navigation): guard Task Card Tags commits and settle the walk | [bob-cli-106.6](bob-cli-106.6.md) | 2026-12-16 15:02:07 EST |
| bob-plugins | [`bob-plugins@cb4c3d1`](https://github.com/bobs-org/bob-plugins/commit/cb4c3d134f92dc5073da15c8f651e46beef61035) | feat(navigation): add Task Card Tags row, key, stage UI, and docs | [bob-cli-106.7](bob-cli-106.7.md) | 2026-12-16 15:45:12 EST |
| bob-cli | [`a1b3c96`](https://github.com/bobs-org/bob-cli/commit/a1b3c963c598a97f23d6a6707bfbabf60b98cc0d) | fix(capture): point existing-task tag refusals at Task Card | [bob-cli-106.8](bob-cli-106.8.md) | 2026-12-16 16:18:28 EST |
| bob-cli | [`fa73a6e`](https://github.com/bobs-org/bob-cli/commit/fa73a6eddc99b2c3c5eadc1ada6a8ddb38546ca4) | docs(config): trim capture rows back under the reference word budget | [bob-cli-106](README.md) | 2026-12-16 16:42:37 EST |
| bob-cli | [`c855c07`](https://github.com/bobs-org/bob-cli/commit/c855c073d7ff7a6cbb1bc849c42684236a40e399) | fix(tasks): accept Next and Blocked marks in the task-line tag contract | [bob-cli-106](README.md) | 2026-12-16 17:14:22 EST |
| bob-plugins | [`bob-plugins@936cd94`](https://github.com/bobs-org/bob-plugins/commit/936cd9463fbadbfa2152ef10459a0dfc340ecf0d) | fix(navigation): let Task Card Tags edit Next and Blocked tasks | [bob-cli-106](README.md) | 2026-12-16 17:15:06 EST |
| bob-cli--plans | [`bob-cli--plans@ad235b1`](https://github.com/bobs-org/bob-cli--plans/commit/ad235b184aa2558f9769d798166dbee85aeba996) | chore(plans): mark the Task Card Tags epic plan done | [bob-cli-106](README.md) | 2026-12-16 17:15:40 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-106.3][1] | epic scope | 1 |
| read-by | [agent:bob-cli-106.4][2] | epic context for phase 106.4 | 1 |
| read-by | [agent:bob-cli-106.6][3] | Need parent epic context and sibling phases | 1 |
| read-by | [agent:bob-cli-106.land][4] | Need the epic scope, children, and linked plan file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-106.6/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-106.land.md

<!-- sase:referenced-by:end -->
