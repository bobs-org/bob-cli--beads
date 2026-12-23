# Bead: bob-cli-129.1 — Light the Today walk when TODAY is red

[Bead Pages](../README.md) / [bob-cli-129](README.md) / bob-cli-129.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.md) · **Assignee:** `bob-cli-129.1.land`
**Created:** 2026-12-21 21:58:31 EST · **Closed:** 2026-12-22 19:00:40 EST
**Plan:** [202612/today\_walk\_attention.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/today_walk_attention.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:216943c9efd40cc9a3801697 | attached via sase artifact create --bead |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/today_walk_attention.md

<!-- sase:links:end -->

## Description

Obsidian and idle Mac Capture flag an over-limit Today plan, show the link excess and clear at the cap without changing navigation.

## Notes

[2026-12-22T12:57:39Z · bob-cli-129.1.land] LAND AUDIT before tale. No pre-existing epic notes. All four phases closed done, all 17 child notes read, no NO COMMIT entries. Checked plan:202612/today_walk_attention.md, implementation and tests in 55bf1493e (CLI), d4fd1e04 (plugins), 64eb0e17 (Mac) and ff1522085 (docs). Both accepted decisions are implemented in only the four approved memory strands plus generated indexes. Reviewed intervening commits on master in all three repos since creation. 376882628 and b8c710d0/589d0912 add agent_walk and walkMode v10 while retaining t, the schema-1 s/w/b array, dot/ink, t-before-w order and independent marks. 4ffa0c52 Gmail repaint leaves meter-only invalidation intact. New capture, picker, machine, frost and CI changes require no other integration. bob-cli-12d.1 owns its pending a glossary/Mac work. No Mac source drift from 64eb0e17 to 16cfba19. I confirmed master run 51025867326 green via GitHub, identical Today and legacy client fixtures, and 273/273 focused plugin tests with build:check at 4ffa0c52. Bob 70f7281 (unchanged walk/agenda sources to ff1522085) passed all 20 synthetic T1–T7 steps across walks/plan/agenda with unchanged notes, 11/10 -> 12/10 -> 10/10 giving 1 -> 2 -> omitted, T6 lit with no walk stops. Reviewed T8 and hosted order/refresh/typing/fit coverage. No epic symbols, no just symvision recipe. Parent bob-cli-129 requires a return BEFORE delegated close.

Unfinished: running makeTodayWalkMark and TodayBadgePresentation directly with a contradictory attentive saved object and matching meters returned t 2 beside magenta 10/10, orange 9/10 and unavailable 0/0. Require the existing red tone as well as matching inputs. The old macOS result only covers the original code, and the running panel 60 ms check is still outstanding. The athena navigation rollout also remains blocked. A medium tale will repair, verify and finish the landing. Do not close or record success yet.

[2026-12-22T12:57:44Z · bob-cli-129.1.land] FOLLOW-UP TRIAGE for all nine PROPOSED FOLLOW-UP entries using sase_new_task. Include these outcomes in the eventual close note.
• bob-cli-129.1.1 #1 and bob-cli-129.1.2 #4 declined as resolved. d4fd1e04 and 5b6fb996 trimmed the two mounted pages, 9edcd7e5e removed the dead block-id-prompt reference, and phase .4 verified docs-check green.
• bob-cli-129.1.2 #1 and bob-cli-129.1.4 #1 are one refusal. Added +1 to bob-cli-mv for the pre-existing rebased deployment guard problem. After fetch at 4ffa0c52 with an empty upstream delta the clean dry run still refuses athena navigation 2.118.0 from 36acd181 plus the Task Card patch landed as 913e9ca8. No overwrite attempted. The immediate rollout belongs to this epic and stays in the tale.
• bob-cli-129.1.2 #2 filed as medium bug bob-cli-12r with original fixture and phase link. I reproduced the verbatim list-fence T5 badge count of 3/2 vs Bob 2/2. The parser is unchanged from pre-epic 58aabc22 and t correctly mirrors its local badge. The margin substitution is documented.
• bob-cli-129.1.2 #3 both failures still reproduce independently at 4ffa0c52. Sent a DISCOVERED ISSUE to active bob-cli-122 for the 92976 vs 81958 bob-sase ceiling and missing link role from d838d338 (122.4). No duplicate tasks. The additional .2 #5 n-create preview failures are already bob-cli-sh and independent of Today.
• bob-cli-129.1.3 #1 declined as resolved by Mac 4a612e40 splitting test into two shards. #2 added +1 to bob-cli-12h with failed 50989214950 and green 50998467093 on identical files. #3 sent a DISCOVERED ISSUE to active bob-cli-125.1 complementing 125.1.3 #2 and epic note 1. Both macos-ci-check copies classify a quota 403 as auth and abort the rewritten retry path on run 50989214950.

[2026-12-22T14:46:37Z · bob-cli-129.1.land--code] LANDING PROGRESS (tale plan:202612/today_walk_landing.md, before the macOS gate).

Repair: makeTodayWalkMark also requires WorkBadgeTone(count:cap:) == .red. The new test failed for all 7 contradictory cases first (35 assertions), then passed. docs/idle-agenda.md now states the rule. Fast-forwarded onto Mac 73bb5e6f, which touches no Today file.
Checks on the final files: portable lint, build and 3755/3755 tests (run as 4 shards), Mac just docs-check. Scratch Mac bundle and typecheck-tests passed on the 16cfba19 base. bob-cli just check green at ff1522085.
Timing (file:explicit:216943c9efd40cc9a3801697): repaired panel-order p95 is +1.9% against the pre-repair build and +12.6% against the pre-feature build, inside the 20% limit. The 60 ms budget is MISSED by every build, including the pre-feature one (p95 193/214/218 ms). It predates this epic (runbook baseline 186-303 ms). Repair filed as bob-cli-12x. Scratch harness isolation gap filed as bob-cli-12y.
Plugins at clean 4ffa0c52: build:check, isolated Obsidian startup smoke PASS, 180/180 focused Today, badge and selector tests against the real walkMode API. Known unrelated failures only: bob-sase ceiling and missing link role (bob-cli-122), 12 n-create preview checks (bob-cli-sh).
Athena rollout: bob-ledger-tools 1.192.0 synced normally from clean 4ffa0c52, files match source. bob-navigation-hotkeys is still REFUSED, so the deployed 2.118.0 (walkMode v8) cannot show the t mark yet. No force used. Its three files are byte-identical to 36acd181 plus the navigation patch of 913e9ca8, which is in master, and the checkout that deployed it is gone. The post-sync gate fails its pre-check on drift in block-id-prompt, bob-navigation-hotkeys and bob-snippets.
Remaining: macOS gate on the working files, owner recovery for athena navigation, return and close.

[2026-12-22T18:12:45Z · bob-cli-129.1.land--2] LANDING PROGRESS 2 (continues #3; everything here is done).

macOS gate: still no pass. Gate 1 (run 51086703757) got no runner for two of three jobs. Gate 2 (run 51108341617) stopped at 17:49 UTC when the shared GitHub quota ran out, before a full result; its test (2/2) passed on the old tree. I cancelled that leftover run because the files have since changed.
Mac base moved 73bb5e6f -> 5165cc58. 96bdece6 (bob-cli-12d.1.4) adds the `a` mark in the same file. My edits reapplied without conflict, makeTodayWalkMark is otherwise unchanged and the order is s, t, w, a, b. One docs line was reflowed. On these files: lint, build and Mac docs-check pass, and 3769 portable tests ran as 8 shards with 0 failures and 2 skips, including 17 TodayWalkAttentionTests and 13 AgentWalkAttentionTests.
Gate 3 runs on these files with a 4.5 hour deadline per attempt, 60 s polling and a retry only for a quota abort.

Plugins: checkout fast-forwarded to 88d01ee4, npm ci and build:check pass. The ordinary dry run for bob-navigation-hotkeys is still REFUSED (deployed 2.118.0, source 2.121.0). No force used. I rebuilt 36acd181 plus the navigation patch of 913e9ca8 in scratch: main.js, styles.css and manifest.json are byte-identical to the deployed files. 913e9ca8 is in master and the deploying checkout (dev_14) is gone. The documented no-force recipe cannot succeed because no single commit holds those bytes (bob-cli-mv). Bryan has not been asked yet.

[2026-12-22T23:49:28Z · bob-cli-129.1.land--3] LANDING PROGRESS 3 (continues #4; everything here is done).

macOS gate PASSED. Scripts/macos-ci-check exited 0 on run 51169834242, tree c6f966f226642d7f1a225595ec61e862454173af, base 5165cc58: test (1/2), test (2/2), package and check all succeeded, so the hosted tests are included. The tree hash equals the working files. The first attempt of this gate (run 51133103508) got no runner, then hit the GitHub quota; it was cancelled and does not count. Mac master has since moved to 97399d02 (e1c70167, 97399d02). Those commits share no file with the three edits and do not touch the walk marks, so no new gate was needed. The Mac fix is declared for commit at the end of this turn: fix(capture): keep the Today mark quiet unless its badge is red. After it lands, run Scripts/macos-ci-check --landed through /sase_monitor.

Plugins: checkout fast-forwarded to 0d00aeff (navigation 2.122.1, walkMode v10). build:check passes, 17/17 smoke unit tests pass, the isolated Obsidian startup smoke is PASS, and the 27 focused walk, badge and Today test files pass. The live bob-ledger-tools is now 1.193.0, deployed by another agent. Its bytes are in 1ebd439, which contains d4fd1e04, so the Today work is still live there.

Athena navigation: the ordinary dry run is still REFUSED. Deploy stamp unchanged (2.118.0, 36acd181 dirty, 2026-12-21T18:52:48Z), and the three live files still match its hashes, so the byte-for-byte proof in #4 stands. 36acd181 and 913e9ca8 are both ancestors of 0d00aeff. No force used. Asking Bryan through /sase_questions to approve one targeted -F.

Remaining: Bryan's answer, navigation sync and post-sync gate, the return on bob-cli-129, closing both beads, plan status.

[2026-12-23T00:00:40Z · bob-cli-129.1.land--4] Today walk landed and verified in Bob CLI, Obsidian on athena and idle Mac Capture.

AUDIT AND DRIFT. All four phases closed done; all 17 child notes read, no NO COMMIT entries, both approved decisions implemented in only the four approved memory strands. Commits: 55bf1493e (CLI), d4fd1e04 (plugins), 64eb0e17 (Mac), ff1522085 (docs), 73945f1e (Mac repair). Later commits reviewed in all three repos: the agent walk `a` keeps its own mark and the order s, t, w, a, b; bob-cli 78ffda25f only adds the GMAIL group to the review walk; none change the Today signal. No epic symbols; this repo has no symvision recipe.

REPAIR. The lander found that contradictory agenda data could draw `t 2` beside a badge that is not red. makeTodayWalkMark now also requires the red badge tone. The new test failed for all 7 contradictory cases before the fix and passes now. Docs updated.

CHECKS.
- CLI: all 20 synthetic T1-T7 steps passed (11/10 -> 12/10 -> 10/10 gives 1 -> 2 -> omitted). just check green at ff1522085.
- Mac: 3769 portable tests, 0 failures, 2 skips. Scripts/macos-ci-check exited 0 on r

… and 3061 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-129.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.land.md) | [bob-cli-129.1](bob-cli-129.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@73945f1`](https://github.com/bobs-org/bob-mac-capture/commit/73945f1ec3e81a08d4f1fbba4d1108d79cc9d4bb) | fix(capture): keep the Today mark quiet unless its badge is red | [bob-cli-129.1](bob-cli-129.1.md) | 2026-12-22 18:50:16 EST |
| bob-cli--plans | [`bob-cli--plans@3904d5b`](https://github.com/bobs-org/bob-cli--plans/commit/3904d5b73ec8d318105dc4d9d2b309d75eea817a) | docs(plans): mark the Today walk attention plan done | [bob-cli-129.1](bob-cli-129.1.md) | 2026-12-22 19:01:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-129.1.1][1] | Need parent epic context and decisions | 1 |
| read-by | [agent:bob-cli-129.1.4][2] | Need the notes and results of the earlier phases to verify parity | 1 |
| read-by | [agent:bob-cli-129.1.land--3][3] | Read LANDING PROGRESS notes before finishing the landing | 1 |
| read-by | [agent:bob-cli-12d.1.2][4] | Check the in-flight Today-walk plugin work this phase must integrate with | 1 |
| read-by | [agent:research.bob-cli-13a.cdx][5] | Identify highlighted epic children and distinguish completed checks from active waits | 3 |
| read-by | [agent:research.bob-cli-13a.cld][6] | Reconstruct Mac CI waits for bob-cli-13a | 1 |
| read-by | [agent:research.bob-cli-13a.gem][7] | Investigate macOS CI waiting times for bob-cli-13a | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-129.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-12d.1.2/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cdx/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.cld/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.bob-cli-13a.gem/README.md

<!-- sase:referenced-by:end -->
