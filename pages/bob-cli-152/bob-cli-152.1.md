# Bead: bob-cli-152.1 — Send tasks into records, notebooks, and prose with \`\>\`

[Bead Pages](../README.md) / [bob-cli-152](README.md) / bob-cli-152.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.land`
**Created:** 2026-12-23 14:47:55 EST · **Closed:** 2026-12-24 17:15:23 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/transfer_tasks_into_notes_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md

<!-- sase:links:end -->

## Description

`>` and `bob task merge` accept records, notebooks, and prose sections. The task becomes a note, written where plain capture at that address would write one, and the original is cancelled with a link to its new home. A reading task is linked and stays open. A `>` line that names a record can no longer create a stray record note.

## Notes

[2026-12-24T22:15:23Z · bob-cli-152.1.land] Verified by the land agent on 2026-12-24. All seven phases are closed, their notes were read, and none is a NO COMMIT note.

CODE. Checked the epic's six bob-cli commits and bob-mac-capture f9bdd1e21, and read the core source (task_merge/note_place.rs, capture/transfer.rs, capture_complete/transfer_assist.rs), against the plan and the accepted decisions (readings = link, checkboxes = convert, extras = none). The one memory edit is glossary:task-merge, as approved.

LANDING CHECKS, in scratch vaults on bob-cli 6eaea565c (grammar 63) with the change below:
1. A reading sent to a record, a record section, a root-field album's record, a notebook (top level, section, beneath a note), and a prose section is linked. Its line stays byte-identical, and a second run is `unchanged`.
2. An ordinary task sent to the same nine places is cancelled with a link to its new home. `bob task merge` writes the same bytes as `>` in the seven forms compared.
3. After a source with every checkbox form, `bob records check`, `bob notebooks check`, and `bob task reconcile` have nothing to report. `bob prose format --check` asks only for a number on a section newly created in a numbered note, exactly as after a plain capture; after that format a retry is still `unchanged`.
4. A missing record, missing source, missing note, trailing text, and every other refusal write nothing, live and dry run.
5. The guard record lines still parse as records, and `\>` leaves no backslash.
6. Bench: each phase stayed inside the 20% budget. Re-measured here with alternating runs (120 each, a 18 December binary against 8054e657c): complete-transfer-section +21% over all of that week's commits, of which plain startup is +11%. No lane covers a reading source, which costs about 4 ms more. macOS CI is green on f9bdd1e21 (run 51627622345).

FIXED WHILE LANDING. capture::transfer_notes::a_signed_capture_signs_a_dated_record_note, added by 2a46f5689, failed in every macOS integration run that reached it and failed the 24 December Release run 51634417245. GitHub's Mac host names are so long that HOST.worker passes the 64-character signer limit, so Bob rightly wrote the note unsigned. The test now sets HOSTNAME. With a 76-character host name it passes 3 of 3 on Linux; the macOS run itself comes after this commit is pushed. The other red macOS test, unresolved_links, is older and is bob-cli-14e.

TESTS. `sase tool run check` passed with this change on fbdcdc1f1 (run 55a7e11e6135c8299e05398046de4960). An earlier run (ba3f1dfe04ced1d64ef4158574fa4e6c) failed only on two known load flakes, bob-cli-gz and the deadline test noted on bob-cli-3j. After moving onto 6eaea565c, 190 CLI tests for transfers, merges, and questions passed. The library tests were not repeated there, because their build was stopped while the host was short of memory; Linux CI is green on that commit.

INTEGRATION. Listed every commit since 48231f489 and reviewed the ones that touch capture, albums, records, or questions. 29cfb2e66 already carries root-field albums into the merge engine, and 88ffba244 kept the section cards. 5284715ec (grammar 63) keeps the `>` notes. Later Mac commits a6bb21ca and 2e5fd291 keep the transfer card. bob-plugins merges only into tasks. Nothing else needed a change.

FOLLOW-UPS. Every proposal was accepted; none was declined.
- 152.1.1: #1 bob-cli-15z, #2 bob-cli-160. Its word-budget remark is in bob-cli-168.
- 152.1.2: #4 bob-cli-161, #5 is known: +1 on bob-cli-gz.
- 152.1.3: #4 is known: +1 on bob-cli-140.
- 152.1.4: #4 bob-cli-162. The glossary gap in #3 is bob-cli-16c, since the approved memory edit did not cover it.
- 152.1.5: #2 bob-cli-163, #3 bob-cli-164.
- 152.1.6: #2 was bob-cli-gz again (+1); its name was hidden by a sase log bug, now bob-cli-16b. #3 bob-cli-165, #4 bob-cli-166, #5 bob-cli-168.
- 152.1.7: #1 bob-cli-167, #2 bob-cli-169, #6 bob-cli-16a.

No --epic-symbol entries, and this repo has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.land/README.md) | [bob-cli-152.1](bob-cli-152.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`4ee816a`](https://github.com/bobs-org/bob-cli/commit/4ee816a061f3bcac06f4cbbbeb0f77c0ffa6dc13) | test(capture): pin the host name in the signed record merge test | [bob-cli-152.1](bob-cli-152.1.md) | 2026-12-24 17:19:18 EST |
| bob-cli--plans | [`bob-cli--plans@7494d10`](https://github.com/bobs-org/bob-cli--plans/commit/7494d108f7bb57a32b1cf2a5ed872f97ef9db4f4) | docs(plan): mark the transfer-tasks-into-notes epic done | [bob-cli-152.1](bob-cli-152.1.md) | 2026-12-24 17:20:09 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.1][1] | Need epic notes and sibling phases | 1 |
| read-by | [agent:bob-cli-152.1.2][2] | Need the epic context and notes | 1 |
| read-by | [agent:bob-cli-152.1.3][3] | Epic notes | 1 |
| read-by | [agent:bob-cli-152.1.4][4] | Epic notes and decisions | 1 |
| read-by | [agent:bob-cli-152.1.5][5] | Need the parent epic's notes and phase status | 1 |
| read-by | [agent:bob-cli-152.1.6][6] | Check epic notes and phase states | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.4/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.5/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.6/README.md

<!-- sase:referenced-by:end -->
