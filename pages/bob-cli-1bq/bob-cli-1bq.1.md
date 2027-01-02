# Bead: bob-cli-1bq.1 — Idea notes for parked tasks

[Bead Pages](../README.md) / [bob-cli-1bq](README.md) / bob-cli-1bq.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.plan.md) · **Assignee:** `bob-cli-1bq.1.land`
**Created:** 2026-12-31 13:25:44 EST · **Closed:** 2027-01-02 09:34:19 EST
**Plan:** [202612/idea\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/idea_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/idea_notes.md

<!-- sase:links:end -->

## Description

A large area or project note can name an idea note that holds its parked tasks. A background pass moves tasks in and out by what they are now, every Bob tool still treats them as the owner's tasks, and the owner's card links to the note with a count for each priority.

## Notes

[2026-12-31T23:08:36Z · bob-dispatch] Bob task updated

\```text
+ Note: Make sure you actually perform this migration for me (e.g. move the sase_idea file somewhere appropriate yourself--a gate is fine, but I shouldn't need to edit files or run commands myself).
\```

The Bob Task section of bob-cli-1bq is the current version.

[2027-01-02T07:07:01Z · bob-cli-1bq.1.land] Landing triage (bob-cli-1bq.1.land). Every PROPOSED FOLLOW-UP of the 15 phases has one outcome below.

Fixed in the landing commit:
- 1bq.1.5 #1: a queued reading insert now avoids IDs promised in the other note of a pair (src/native/note_queue/reading.rs, with a test). It was a gap in this epic's own ID rule.
- Found while landing: CI's `package` job was red since 5bdc7df5e, because the crate passed 9 MiB (9,457,623 bytes). Nine large inline test modules moved to `tests.rs` files, which the package leaves out: 9,290,702 bytes. No test was changed or dropped.

Already tracked, so corroborated with +1:
- bob-cli-197 package size limit
- bob-cli-18x task-tags fallback fixture (1.1, 1.6, 1.13)
- bob-cli-12q "a pane that opens before the vault write" flake (1.1, 1.9)
- bob-cli-gz september_shaped_vault_finishes_fast, 250 ms (1.5, 1.10)
- bob-cli-141 docs-check 10-minute build (1.14)
- bob-cli-12o prepared completion refused after a green check (1.15)
- bob-cli-19z one_off_labels_hide_after_the_commit waits on the real vault lock (1.10)
- bob-cli-1bl agent notes cache flake (1.5)

Noted on the in-progress epic bob-cli-3j: deadline_override_keeps_working (1.10).

New tasks, marked ready:
- bob-cli-1c3 Alt+P freeze on a large note (1.1)
- bob-cli-1c4 prose task band tests fail since the year changed (1.6, 1.9, 1.13)
- bob-cli-1c5 sub-project target of ^prj written into dependsOn (1.6)
- bob-cli-1c6 the & picker offers ^prj its own tasks (1.3)
- bob-cli-1c7 Gmail filing test flake on macOS CI (found while landing)
- bob-cli-1c8 merge a late server edit into the moved copy (1.14)
- bob-cli-1c9 move a parked task into a new project note while capturing it (1.8)

Declined:
- 1.10, LINKED FROM order after `bob ideas sync`: the next reconcile puts the lines in order within one tick, and nothing is lost.
- 1.13, look at the confirm stage in real Obsidian: its behavior is tested with the fake DOM and the built bob, and it reuses existing stage CSS. Bryan will see it on first use.
- 1.9, Ledger Tools `↗ note` chips: the chip names the note that it links to, which is the documented rule for links.

Integration: every other commit since 7211db531 in bob-cli, and four in bob-plugins, were read. None looks up task notes in a way that should use the pair.

Epic note #1 (perform the migration): no phase did it. A gate turn now asks Bryan, and its commands do the whole move on the Mac. The exact script was rehearsed on a copy of the real vault with a stand-in for Obsidian: 74 sase and 73 bob tasks moved, all block IDs and statuses matched, `bob ideas check` had 0 errors, and undo brought every task home. The epic closes after that gate.

[2027-01-02T07:25:20Z · bob-cli-1bq.1.land] Triage, added: bob-cli-1ca (found while landing) tracks apollo's compile queue starting bob_cli builds with too little memory. It killed two landing checks; neither reached the tests, and neither had a compiler error.

[2027-01-02T14:34:19Z · bob-cli-1bq.1.land] Landed. This adds to the landing triage in notes #2 and #3, which hold the outcome of every PROPOSED FOLLOW-UP and every declined one.

VERIFIED
- Read all 15 phase beads and their notes again. No NO COMMIT notes. Every follow-up has an outcome, and the eight tasks filed for them (bob-cli-1c3 to bob-cli-1ca) exist and are ready.
- DECISIONS: due_tasks = wait (place.rs DueToday, and live `Due today` groups), no_gain = carry_on, old_notebook = rename (now sase_zorg_ideas), and both memory switches. The epic edited only the five authorized memory notes.
- Epic note #1 (perform the migration): Bryan answered the gate with both options. Checked in vault history: sase 127 tasks before and after, 74 of them now in sase_ideas; bob 100 before and after, 73 in bob_ideas. Same tasks and block IDs, no duplicate ID. sase.md went from 1,070 to 481 lines, bob.md from 911 to 302.
- Live on hypnos: `bob ideas check` has 0 errors and 0 warnings, and the tick step works by itself (commit 9116413e68 at 08:50 grouped the tasks due today). All 15 plugin bundles there equal bob-plugins master. No open vault conflicts.
- CI and macOS are green on dc4b9bd38. This turn changed no code, so no local check was run.

INTEGRATED
- New since the triage: a616bfe0b, 4522f1d88 and dc4b9bd38 here, 98f5f9b7 and 41aa2a8c in bob-plugins (waiting agents and `sase @auto`). No change was needed. Tried with the built bob on a scratch vault with a pair: editing a parked task as @owner+id with %sase:auto, a new agent that waits for or depends on a parked task, and `bob agents place -t owner:id` all find the task in the idea note and give the right result.

FOLLOW-UP
- +1 on bob-cli-1aj: one held queue change is still answered and reopened about every minute. It began on 2026-12-28, before this epic, and has nothing to do with idea notes.

No epic symbols. This repository has no symvision recipe.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) | [bob-cli-1bq.1](bob-cli-1bq.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`60ed9c1`](https://github.com/bobs-org/bob-cli/commit/60ed9c120516fd5ffe02bf12d5ba7992ad4600b9) | fix(package): keep large test modules out of the published crate | [bob-cli-1bq.1](bob-cli-1bq.1.md) | 2027-01-02 03:02:05 EST |
| bob-cli--plans | [`bob-cli--plans@74471c4`](https://github.com/bobs-org/bob-cli--plans/commit/74471c481c6200fec67e10a7624191fe66a4b617) | chore(plans): mark the idea notes epic plan done | [bob-cli-1bq.1](bob-cli-1bq.1.md) | 2027-01-02 09:35:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1bq.1.5][1] | See sibling phase status | 1 |
| read-by | [agent:bob-cli-1bq.1.6][2] | See sibling phase state | 1 |
| read-by | [agent:bob-cli-1bq.1.7][3] | See sibling phase notes for idea note helpers | 1 |
| read-by | [agent:bob-cli-1bq.1.land][4] | Need the epic's own notes again to answer each one in the triage note | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.6/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.7/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1bq.1.land.md

<!-- sase:referenced-by:end -->
