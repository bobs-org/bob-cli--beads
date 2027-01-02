# Bead: bob-cli-1by.1.1 — Say what starts a waiting agent

[Bead Pages](../README.md) / [bob-cli-1by.1](bob-cli-1by.1.md) / bob-cli-1by.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1by.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.plan.md) · **Assignee:** `bob-cli-1by.1.1` · **Size:** small
**Created:** 2027-01-01 18:56:55 EST · **Closed:** 2027-01-01 22:59:39 EST
**Plan:** [202701/waiting\_agents\_pick\_late.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202701/waiting_agents_pick_late.md)

## Description

words: add one line to the waiting chip's tooltip and to `bob agents requests` that says what will start the agent, held in the shared vectors, then deploy the plugin.

## Notes

[2027-01-02T00:56:08Z · bob-cli-1by.1.1] PROPOSED FOLLOW-UP: Hardcoded 2027-01-02 rollover date in bob-plugins unit tests fails on 2027-01-02 — test-ledger-tools-albums-data.cjs:1120, test-ledger-tools-notebooks-data.cjs:658, and test-ledger-tools-projects-data.cjs:1066 hardcode new Date(2027, 0, 2) as nextDay and assert it differs from today; compute nextDay relative to the plugin local day instead.

[2027-01-02T00:56:21Z · bob-cli-1by.1.1] PROPOSED FOLLOW-UP: Year-rollover failure in bob-plugins test-navigation-prose-task-band.cjs — lines 733 and 819 expect "Done Dec 14" (same year) but receive "Done Dec 14, 2026" in 2027 (also noted on bob-cli-1bq.1.13).

[2027-01-02T03:59:39Z · bob-cli-1by.1.1--2] Closed by explicit `sase stitch create -B close` after create_commit landed 2e14cd99f ("feat(agents): show what starts a waiting agent in wait words and requests CLI"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open bob-cli-1by.1.1` if more work remains.

## Dependencies

- **Blocks:** [bob-cli-1by.1.2](bob-cli-1by.1.2.md) ✓ · ⧖ 2027-01-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1by.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1by.1.1.md) | [bob-cli-1by.1.1](bob-cli-1by.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2e14cd9`](https://github.com/bobs-org/bob-cli/commit/2e14cd99f2e6ef2b749c222925bab27bb7620ef9) | feat(agents): show what starts a waiting agent in wait words and requests CLI | [bob-cli-1by.1.1](bob-cli-1by.1.1.md) | 2027-01-01 22:58:57 EST |
| bob-plugins | [`bob-plugins@98f5f9b`](https://github.com/bobs-org/bob-plugins/commit/98f5f9b7009e205ad54e572616db23230721bb5a) | feat(ledger-tools): show what starts a waiting agent in wait chip tooltips | [bob-cli-1by.1.1](bob-cli-1by.1.1.md) | 2027-01-01 22:59:57 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1by.1.2][1] | see what phase 1 landed | 1 |
| read-by | [agent:bob-cli-1by.1.7][2] | Notes of earlier phases for turn-on | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1by.1.7/README.md

<!-- sase:referenced-by:end -->
