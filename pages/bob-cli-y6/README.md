# Bead: bob-cli-y6 — Task birth and close minutes

[Bead Pages](../README.md) / bob-cli-y6

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6r.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6r.plan.md) · **Assignee:** `bob-cli-y6.land`
**Created:** 2026-12-14 20:23:41 EST · **Closed:** 2026-12-15 09:16:41 EST
**Plan:** [202612/task\_birth\_close\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/task_birth_close_minutes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_birth_close_minutes.md

<!-- sase:links:end -->

## Description

Every task Bob witnesses being born or closed records that minute in an optional, Bob-owned companion field beside Tasks' unchanged date fields; date marks show the minute for today (`+ 19:15`, `✓ 19:42`, `⊘ 08:03`); a note written in its task's recorded birth minute is no longer stamped; and no history is invented or rewritten.

## Notes

[2026-12-15T07:46:55Z · bob-cli-y6.11.1.land] DISCOVERED ISSUE: Rust/JS closed_at parity on re-close (proposed by bob-cli-y6.11.1.2 note #1, triaged by the bob-cli-y6.11.1 land agent). The bob-plugins close-field twin (task-status-cycler/src/022, nav 016; bob-plugins ef888b18) strips every stale [closed_at::] on every taskCloseSet AND taskCloseClear, then places a witnessed minute, so a re-close never keeps a stale minute. Phase bob-cli-y6.10's scope says Rust strips closed_at 'on every reopen'; the Rust set_close in src/native/task_close_fields.rs should also strip on every set (Done over Cancelled, re-close on a new day) to match. No bob-cli-owned shared vector pins closed_at bytes for close writes yet: the JS-only minute_cases/minute_clears live in bob-plugins plugins/task-status-cycler/scripts/fixtures/task_close_fields/vectors.json; once y6.10 lands, consider promoting them to a bob-cli shared fixture that both sides run.

[2026-12-15T07:47:00Z · bob-cli-y6.11.1.land] DISCOVERED ISSUE: Promote stays date-only on a bullet that already carries a Tasks field after its text (proposed by bob-cli-y6.11.1.1 note #2, triaged by the bob-cli-y6.11.1 land agent). E.g. '- Pay rent [due:: 2026-12-20]' + Ctrl+Shift+]: per plan:202612/plugin_instant_writers.md the companion rides the single end-of-line '[created_at:: M] [created::D]' edit (task-status-cycler/src/030-task-toggles.js promoteCreatedBirth), which lands inside the Tasks suffix, so the taskInstants resolver refuses and promote falls back to date-only. Valid and documented (docs/task-instants.md Rollout: 'where the resolver refuses, the line is written date-only'), so not a defect, but the acceptance 'promote writes a valid created_at beside the created it adds' misses this subcase. Fix sketch: when the single-edit check fails, place created_at through api.taskInstants.place on the date-only line and emit it as a second insertion edit at the Tasks-run start in original-line coordinates (with cursor mapping), plus a test.

[2026-12-15T07:47:05Z · bob-cli-y6.11.1.land] DISCOVERED ISSUE: Counted-range closes sample the witness clock per row (proposed by bob-cli-y6.11.1.2 note #2, triaged by the bob-cli-y6.11.1 land agent). task-status-cycler setActiveCheckboxStatusLocalWithTaskMetadata (src/180-plugin-editor-edits.js:480) and sampleTasksCommandInstant (src/199f) each sample getWitnessClock once per row, as getCompletionDateString already sampled the date per row before this epic, so an N-row counted close that straddles a minute boundary can stamp rows a minute apart. Each row's minute is still its own true write minute on its own close date, so impact is negligible; thread one clock from the counted loop (src/150-plugin-commands.js) if strict one-sample-per-gesture (decisions:task-log-entries-are-stamped-at-write, extended to companions by the y6 plan) should cover multi-row gestures. The Rust multi-row writers (y6.9/y6.10) face the same choice.

[2026-12-15T09:48:19Z · bob-cli-y6.9.1.land] DISCOVERED ISSUE: bob-plugins Task Split vectors copy lags the bob-cli shared vectors (proposed by bob-cli-y6.9.1.2 note #1, triaged by the bob-cli-y6.9.1 land agent). bob-cli 7751698e (split-keep-births) added SP70-SP74 to tests/fixtures/task_split/vectors.json with an optional input.now (YYYY-MM-DDTHH:MM, absent = no birth minute; SP1-SP69 byte-identical). The hand-copied bob-plugins plugins/bob-navigation-hotkeys/scripts/fixtures/task_split/vectors.json (checked at bob-plugins be303867) still has 69 cases and zero input.now inputs, and nothing compares the copies at test time. Phase bob-cli-y6.11 (which owns the JS twin and its copy) closed before 7751698e landed, so the JS twin's Task Split birth stamping is not pinned by the shared SP70-SP74 cases. Fix: recopy the vectors and have the bob-navigation-hotkeys split vector runner pass input.now as the gesture's birth minute (SP70-SP73 expect [created_at:: M] left of [created:: D]; SP74 is now-on-another-day -> date-only).

[2026-12-15T09:48:24Z · bob-cli-y6.9.1.land] DISCOVERED ISSUE: decide whether capture ref-job and Keep-link reading-task births carry the capture minute (proposed by bob-cli-y6.9.1.3 note #2, triaged by the bob-cli-y6.9.1 land agent). plan:202612/rust_birth_writers.md assumed a capture ref job's worker 'runs bob ref create'; it actually calls highlights_ref::ingest_url directly after the capture gesture, so bob-cli 840f9e6a passes SyncOptions.birth_minute = None there (ingest.rs apply_intake) and docs/task-instants.md Rollout now says capture ref jobs and Keep links' reading tasks stay date-only (ambiguous writer -> date-only). Note the asymmetry: a queued ref's fallback task_line IS stamped with the capture draft minute (b779151f), so a failed job writes a minute while a successful one does not. The job file records the capture instant (created_at), so threading it is feasible if the reading task's created is dated from that same instant. This is a witness-rule classification call for Bryan, not a defect.

[2026-12-15T13:47:14Z · bob-cli-y6.10.1.land] DISCOVERED ISSUE: a capture or bob task relate cancel label on a ^prj stamps the ^prj with the draft clock but its cascaded residents with the post-commit lifecycle settle's own clock (proposed by bob-cli-y6.10.1.3 note #2, triaged by the bob-cli-y6.10.1 land agent). projects/sync_engine.rs samples current_datetime_for_tick_boundary again for the settle, so across a minute boundary the ^prj and the rows it takes can carry different closed_at minutes. Their Cancel Log stamps already split this way before y6. bob projects cancel itself is correct: one minute for the ^prj, every resident, and every Cancel Log entry, pinned by tests/cli/projects/cancel_reopen.rs. docs/task-instants.md Rollout documents the settle run's minute as deliberate. This is the Rust twin of DISCOVERED ISSUE #3 (one clock per multi-row gesture). Fix sketch: thread the draft now into the immediate settle, so the label path matches decisions:project-cancel-takes-its-work. Later projects sync and vault-maintenance cascades of a ^prj cancelled in Obsidian should keep their own run minute.

[2026-12-15T13:47:19Z · bob-cli-y6.10.1.land] DISCOVERED ISSUE update on #1 (shared close-minute fixture; required by plan:202612/rust_close_writers.md, recorded by the bob-cli-y6.10.1 land agent). The parity half of #1 is resolved: bob-cli 5d567bb9 made Rust set_close and insert_close_at strip every closed_at before writing, and every clear strip it too. src/native/task_close_fields/tests.rs copies all 15 bob-plugins minute_cases and minute_clears whose family bytes agree, verbatim, and they pass byte for byte. Still open: a bob-cli-owned shared close-minute fixture that both sides run. It needs per-family expectations, because the families differ on purpose. JS Done re-append removes [cancelled::], while Rust Done keeps it. JS has a re-append Cancel, while Rust Cancel only upserts in place. So promote the JS minute_cases with a family or engine discriminator, not as one expected string.

[2026-12-15T14:16:41Z · bob-cli-y6.land] Landed. VERIFIED (step 1): read all 12 phases and the 4 nested child epics (y6.8.1, y6.9.1, y6.10.1, y6.11.1) with every note; reviewed the epic commits (bob-cli e805ab23 32b6a892 1e287d8f 8b37b714 129c4232 ff09d64d e42e4c3e 644e50ec ac58066d 1b83084e f76b4714 62d36598 d1f1583a b779151f 7751698e 840f9e6a 8f8f0dfc 749f0383 c4aed87a 5d567bb9 2a10fd6b 4d965c3f de1fecac c1cbd7b8; bob-plugins 2c8f0883 ce97dbf9 35af5858 15221d09 c6915da7 29081149 ef888b18 be303867 1b03da71) against the plan. Every reviewer DECISION was honored: value_shape=datetime ([created_at::]/[closed_at::] YYYY-MM-DDTHH:MM), close_keys=one_key (task_close_fields.rs place_close_minute/strip_close_minute and the JS 022/016 twin), note_gate_grace=strict (note_stamp.rs in_birth_minute + JS twins, NS18-NS36), memory_note_bullet (glossary:note-bullet Content updated), memory_decision_record (decisions:task-lines-carry-birth-and-close-minutes). Child plans rust_birth_writers, rust_close_writers, plugin_instant_writers, date_mark_minutes are status: done. Phase follow-ups resolved in-epic: y6.5#1 (book overwrite carries chapter created_at, 840f9e6a), y6.5#2 (guard.rs without_close_date_stamp drops a closed_at before #hide), y6.5#3 (JS removal collapse, 35af5858). Gate evidence: y6.10.1 land ran just check (15908 passed, 0 failed) and just docs-check on c1cbd7b8, the current bob-cli HEAD; this landing changed no bob-cli files.
INTEGRATION (step 2): non-epic commits since start: bob-cli y7 prose album (6cb7d2fb d68a131d 72aec4ea 222c6df2; no task writers), d25c60bf (ref match order), agents 39ed6113/8e9839b5/623e6bc5/f79b2674 (requests titles use note_tasks clean_description, bind lands its link left of the companion, %a captures go through format_task_line), v0.9.1 release; bob-plugins 0e1378b8 agent chips, 84b96e1e Align, 2aa7b16c/da008a70/875e7bcc prose, d725d725 Keep viewer: none duplicates or conflicts with the companions. Epic-caused gaps fixed in this landing (bob-plugins): (a) DISCOVERED ISSUE #4: recopied tests/fixtures/task_split vectors.json + README.md (SP70-SP74 input.now) byte for byte, and scripts/test-navigation-task-split-vectors.cjs now passes input.now as the gesture minute with the real taskInstants resolver (all 74 pass; mutation without the minute fails SP70); (b) y6.7#1: pomodoroClockTaskLabel (ledger-tools 036, cycler 062) drops whole [key:: value] fields like bob's INLINE_FIELD_RE, so the pomodoro_clock_mixed notice no longer leaks '2026-12-14T19:15]' from every stamped task (new tests in both plugins fail on the old code). npm test exit 0 (12409 pass/0 fail, perf 48/48), npm run docs:check pass, bob plugins sync deployed bob-ledger-tools and task-status-cycler on athena. Every shared fixture (task_split, task_instants, note_stamp x4, task_cancel, offer_close, relation_complete, mail_close x2, req_close x2, pomodoro_clock x2) is now byte-identical to bob-cli. HOSTS: apollo and the Mac still need 'bo

… and 952 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-y6.1](bob-cli-y6.1.md) | Stop Task Split and promote leaking inline fields | ✓ closed | small | 2026-12-14 | 1 | 2 |
| [bob-cli-y6.10](bob-cli-y6.10.md) | Rust writers stamp witnessed closes | ✓ closed | large | 2026-12-14 | 1 | 0 |
| [bob-cli-y6.11](bob-cli-y6.11.md) | Plugin writers stamp witnessed births and closes | ✓ closed | large | 2026-12-14 | 1 | 0 |
| [bob-cli-y6.12](bob-cli-y6.12.md) | Notes in the birth minute stay unstamped | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y6.2](bob-cli-y6.2.md) | One Rust close-field pair helper | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y6.3](bob-cli-y6.3.md) | One JS close-field pair helper | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y6.4](bob-cli-y6.4.md) | Native DQL datetime typing parity | ✓ closed | medium | 2026-12-14 | 1 | 1 |
| [bob-cli-y6.5](bob-cli-y6.5.md) | Instant contract, shared vectors, and Rust readers | ✓ closed | large | 2026-12-14 | 1 | 1 |
| [bob-cli-y6.6](bob-cli-y6.6.md) | Rust lints, tidy repair, and additive JSON | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y6.7](bob-cli-y6.7.md) | JS instant resolver and placement twin | ✓ closed | medium | 2026-12-14 | 1 | 2 |
| [bob-cli-y6.8](bob-cli-y6.8.md) | Date marks show today's minute | ✓ closed | large | 2026-12-14 | 1 | 0 |
| [bob-cli-y6.9](bob-cli-y6.9.md) | Rust writers stamp witnessed births | ✓ closed | large | 2026-12-14 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y6: Task birth and close minutes [closed]"]
    n1["bob-cli-y6.1: Stop Task Split and promote leaking inline fields [closed]"]
    n2["bob-cli-y6.10: Rust writers stamp witnessed closes [closed]"]
    n3["bob-cli-y6.10.1: Rust writers stamp witnessed closes [closed]"]
    n4["bob-cli-y6.10.1.1: Close-pair minute, reopen strips, and engine plumbing [closed]"]
    n5["bob-cli-y6.10.1.2: Capture closes stamp the draft minute [closed]"]
    n6["bob-cli-y6.10.1.3: Project cascades and merges stamp one minute [closed]"]
    n7["bob-cli-y6.11: Plugin writers stamp witnessed births and closes [closed]"]
    n8["bob-cli-y6.11.1: Plugin writers stamp witnessed births and closes [closed]"]
    n9["bob-cli-y6.11.1.1: Plugin births write created_at [closed]"]
    n10["bob-cli-y6.11.1.2: Local close writers write and strip closed_at [closed]"]
    n11["bob-cli-y6.11.1.3: Tasks-command closes gain closed_at [closed]"]
    n12["bob-cli-y6.12: Notes in the birth minute stay unstamped [closed]"]
    n13["bob-cli-y6.2: One Rust close-field pair helper [closed]"]
    n14["bob-cli-y6.3: One JS close-field pair helper [closed]"]
    n15["bob-cli-y6.4: Native DQL datetime typing parity [closed]"]
    n16["bob-cli-y6.5: Instant contract, shared vectors, and Rust readers [closed]"]
    n17["bob-cli-y6.6: Rust lints, tidy repair, and additive JSON [closed]"]
    n18["bob-cli-y6.7: JS instant resolver and placement twin [closed]"]
    n19["bob-cli-y6.8: Date marks show today's minute [closed]"]
    n20["bob-cli-y6.8.1: Date marks show today's minute [closed]"]
    n21["bob-cli-y6.8.1.1: Minute model, api option, and Live Preview folding [closed]"]
    n22["bob-cli-y6.8.1.2: Reading view, Tasks results, rollover, and accessibility [closed]"]
    n23["bob-cli-y6.9: Rust writers stamp witnessed births [closed]"]
    n24["bob-cli-y6.9.1: Rust writers stamp witnessed births [closed]"]
    n25["bob-cli-y6.9.1.1: Birth helper and capture births [closed]"]
    n26["bob-cli-y6.9.1.2: Task Split, req carry, and Keep births [closed]"]
    n27["bob-cli-y6.9.1.3: Ref create and book births [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n0 --> n7
    n7 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n0 --> n17
    n0 --> n18
    n0 --> n19
    n19 --> n20
    n20 --> n21
    n20 --> n22
    n0 --> n23
    n23 --> n24
    n24 --> n25
    n24 --> n26
    n24 --> n27
    n1 -.-> n7
    n1 -.-> n23
    n4 -.-> n5
    n5 -.-> n6
    n7 -.-> n12
    n9 -.-> n10
    n10 -.-> n11
    n13 -.-> n2
    n14 -.-> n7
    n16 -.-> n17
    n16 -.-> n18
    n16 -.-> n23
    n18 -.-> n19
    n19 -.-> n7
    n19 -.-> n23
    n21 -.-> n22
    n23 -.-> n2
    n23 -.-> n12
    n25 -.-> n26
    n25 -.-> n27
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.1/README.md) | [bob-cli-y6.1](bob-cli-y6.1.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.10.md) | [bob-cli-y6.10](bob-cli-y6.10.md) | 0 |
| [bbugyi200.athena.bob-cli-y6.10.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.1/README.md) | [bob-cli-y6.10.1.1](bob-cli-y6.10.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.10.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.2/README.md) | [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.10.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.3/README.md) | [bob-cli-y6.10.1.3](bob-cli-y6.10.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.10.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md) | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) | [bob-cli-y6.11](bob-cli-y6.11.md) | 0 |
| [bbugyi200.athena.bob-cli-y6.11.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.1/README.md) | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.11.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.2/README.md) | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.11.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.3/README.md) | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md) | [bob-cli-y6.11.1](bob-cli-y6.11.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.12/README.md) | [bob-cli-y6.12](bob-cli-y6.12.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.2/README.md) | [bob-cli-y6.2](bob-cli-y6.2.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.3/README.md) | [bob-cli-y6.3](bob-cli-y6.3.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.4/README.md) | [bob-cli-y6.4](bob-cli-y6.4.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.5.md) | [bob-cli-y6.5](bob-cli-y6.5.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.6/README.md) | [bob-cli-y6.6](bob-cli-y6.6.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.7/README.md) | [bob-cli-y6.7](bob-cli-y6.7.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.8.md) | [bob-cli-y6.8](bob-cli-y6.8.md) | 0 |
| [bbugyi200.athena.bob-cli-y6.8.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.1/README.md) | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.8.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.2/README.md) | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.8.1.land/README.md) | [bob-cli-y6.8.1](bob-cli-y6.8.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.9.md) | [bob-cli-y6.9](bob-cli-y6.9.md) | 0 |
| [bbugyi200.athena.bob-cli-y6.9.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.1/README.md) | [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.9.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.2/README.md) | [bob-cli-y6.9.1.2](bob-cli-y6.9.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.9.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.3/README.md) | [bob-cli-y6.9.1.3](bob-cli-y6.9.1.3.md) | 1 |
| [bbugyi200.athena.bob-cli-y6.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md) | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2 |
| [bbugyi200.athena.bob-cli-y6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md) | [bob-cli-y6](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e805ab2`](https://github.com/bobs-org/bob-cli/commit/e805ab23cb1e9ef141a4b79dddfc424f8a2224ff) | docs(relations): name the plugins' close-field twin as the Done writer | [bob-cli-y6.3](bob-cli-y6.3.md) | 2026-12-14 20:45:53 EST |
| bob-plugins | [`bob-plugins@2c8f088`](https://github.com/bobs-org/bob-plugins/commit/2c8f088331c1421847a8ff77b49e736247374ba8) | refactor(plugins): route task close dates through one shared twin | [bob-cli-y6.3](bob-cli-y6.3.md) | 2026-12-14 20:46:37 EST |
| bob-cli | [`32b6a89`](https://github.com/bobs-org/bob-cli/commit/32b6a8922c1b2569a66001f584acdf9ce8169240) | refactor(tasks): route every close-date write through one pair helper | [bob-cli-y6.2](bob-cli-y6.2.md) | 2026-12-14 20:55:43 EST |
| bob-cli | [`1e287d8`](https://github.com/bobs-org/bob-cli/commit/1e287d8fc9514125b787b85603621ed9ace500de) | fix(split): keep inline fields out of a split task's title, ID, and alias | [bob-cli-y6.1](bob-cli-y6.1.md) | 2026-12-14 21:14:48 EST |
| bob-plugins | [`bob-plugins@ce97dbf`](https://github.com/bobs-org/bob-plugins/commit/ce97dbf9cb11e96001da2c751dd6f6fe70c79053) | fix(split): keep inline fields out of split tasks and normalize promoted datetimes | [bob-cli-y6.1](bob-cli-y6.1.md) | 2026-12-14 21:15:24 EST |
| bob-cli | [`8b37b71`](https://github.com/bobs-org/bob-cli/commit/8b37b7140fb70022ed87992d8b9200effc926981) | feat(query): type minute datetimes like Dataview in native DQL | [bob-cli-y6.4](bob-cli-y6.4.md) | 2026-12-14 21:42:56 EST |
| bob-cli | [`129c423`](https://github.com/bobs-org/bob-cli/commit/129c42320fd45d5e3bbf42dfc75348a02aed1008) | feat(tasks): add the task-instants contract, shared vectors, and Rust readers | [bob-cli-y6.5](bob-cli-y6.5.md) | 2026-12-14 22:14:54 EST |
| bob-cli | [`ff09d64`](https://github.com/bobs-org/bob-cli/commit/ff09d64db79d17f6fa4e4eaf32f9b4229a6b0f37) | docs(tasks): list the bob-plugins task-instant readers in the rollout | [bob-cli-y6.7](bob-cli-y6.7.md) | 2026-12-14 22:49:28 EST |
| bob-plugins | [`bob-plugins@35af585`](https://github.com/bobs-org/bob-plugins/commit/35af58589b819428e0609e6178a5f20f343a255c) | feat(ledger-tools): add the taskInstants twin and companion-aware placement | [bob-cli-y6.7](bob-cli-y6.7.md) | 2026-12-14 22:50:11 EST |
| bob-cli | [`e42e4c3`](https://github.com/bobs-org/bob-cli/commit/e42e4c3e7814b620803d1d9796eb4a2ba86deffd) | docs(date-marks): pin Live Preview minute folding, repair exclusion, and reveal | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2026-12-14 23:38:17 EST |
| bob-plugins | [`bob-plugins@15221d0`](https://github.com/bobs-org/bob-plugins/commit/15221d09c83a8fc7a7010afd770ee55fe9948a89) | feat(ledger-tools): fold minute companions into Live Preview date marks | [bob-cli-y6.8.1.1](bob-cli-y6.8.1.1.md) | 2026-12-14 23:39:03 EST |
| bob-cli | [`644e50e`](https://github.com/bobs-org/bob-cli/commit/644e50ec877c549142ac31e923b4f51e6a2d980a) | feat(tasks): lint, tidy, and report task birth and close minutes | [bob-cli-y6.6](bob-cli-y6.6.md) | 2026-12-14 23:46:01 EST |
| bob-cli | [`ac58066`](https://github.com/bobs-org/bob-cli/commit/ac58066d92c037d840259c9c927a9511f845d5e8) | docs(glossary): regenerate the reference glossary from memory | [bob-cli-y6.6](bob-cli-y6.6.md) | 2026-12-14 23:49:14 EST |
| bob-cli | [`1b83084`](https://github.com/bobs-org/bob-cli/commit/1b83084ed42ca345b01116794f508c7a4caa5c6c) | docs(date-marks): pin minute carriers in reading view and Tasks results | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2026-12-15 00:22:51 EST |
| bob-plugins | [`bob-plugins@c6915da`](https://github.com/bobs-org/bob-plugins/commit/c6915da76057a3dd9aff9729f1fcbaf9bdb902cf) | feat(ledger-tools): show minute companions in reading view and Tasks results | [bob-cli-y6.8.1.2](bob-cli-y6.8.1.2.md) | 2026-12-15 00:23:41 EST |
| bob-cli--plans | [`bob-cli--plans@527e215`](https://github.com/bobs-org/bob-cli--plans/commit/527e215a05404df84c329131ac5854b43bca7dac) | chore(plans): mark the date-mark minutes epic done | [bob-cli-y6.8.1](bob-cli-y6.8.1.md) | 2026-12-15 00:37:13 EST |
| bob-cli | [`f76b471`](https://github.com/bobs-org/bob-cli/commit/f76b4714c76f514dd6f16bb40495e273f4816138) | docs(task-instants): list the plugin birth writers that stamp created\_at | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2026-12-15 01:31:26 EST |
| bob-plugins | [`bob-plugins@2908114`](https://github.com/bobs-org/bob-plugins/commit/29081149a6206f73de8394178308ae4bee357de6) | feat(tasks): stamp witnessed birth minutes from plugin task births | [bob-cli-y6.11.1.1](bob-cli-y6.11.1.1.md) | 2026-12-15 01:32:19 EST |
| bob-cli | [`62d3659`](https://github.com/bobs-org/bob-cli/commit/62d36598726aff2f16029ba242f7c71f8a90758f) | docs(task-instants): list the plugin local close writers that stamp closed\_at | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2026-12-15 02:01:15 EST |
| bob-plugins | [`bob-plugins@ef888b1`](https://github.com/bobs-org/bob-plugins/commit/ef888b18da387851e207cfa608fe908b485dbc8e) | feat(tasks): stamp witnessed close minutes from plugin local close writers | [bob-cli-y6.11.1.2](bob-cli-y6.11.1.2.md) | 2026-12-15 02:02:06 EST |
| bob-cli | [`d1f1583`](https://github.com/bobs-org/bob-cli/commit/d1f1583a62820e6ef263d58e2066f86b51ac16f1) | docs(task-instants): list the Tasks-command closes that stamp closed\_at | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2026-12-15 02:31:31 EST |
| bob-plugins | [`bob-plugins@be30386`](https://github.com/bobs-org/bob-plugins/commit/be3038677ce38ee83370befc01a887f89fab4452) | feat(tasks): stamp witnessed close minutes after Tasks set-status commands | [bob-cli-y6.11.1.3](bob-cli-y6.11.1.3.md) | 2026-12-15 02:32:18 EST |
| bob-cli--plans | [`bob-cli--plans@3fca9a5`](https://github.com/bobs-org/bob-cli--plans/commit/3fca9a5edf8560428c8a017d34bfb84ae2f2db4d) | chore(plans): mark plugin\_instant\_writers done after landing bob-cli-y6.11.1 | [bob-cli-y6.11.1](bob-cli-y6.11.1.md) | 2026-12-15 02:48:37 EST |
| bob-cli | [`b779151`](https://github.com/bobs-org/bob-cli/commit/b779151f8312a181a7be48ca1d71298d74c29cb3) | feat(capture)!: stamp capture births with created\_at | [bob-cli-y6.9.1.1](bob-cli-y6.9.1.1.md) | 2026-12-15 03:20:44 EST |
| bob-cli | [`7751698`](https://github.com/bobs-org/bob-cli/commit/7751698e7ba49a475e16e3ea94e111246a030788) | feat(tasks): stamp Task Split, req carry, and Keep births with created\_at | [bob-cli-y6.9.1.2](bob-cli-y6.9.1.2.md) | 2026-12-15 04:09:57 EST |
| bob-cli | [`840f9e6`](https://github.com/bobs-org/bob-cli/commit/840f9e6ac6fa63b934970a277d1c32499bd3f49f) | feat(ref): stamp bob ref create and book births with created\_at | [bob-cli-y6.9.1.3](bob-cli-y6.9.1.3.md) | 2026-12-15 04:23:56 EST |
| bob-cli | [`749f038`](https://github.com/bobs-org/bob-cli/commit/749f0383383c99e8d24eb2de752adff0e69f1eb5) | test(agents): pin a capture-born birth minute through bob agents bind | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2026-12-15 05:07:03 EST |
| bob-cli | [`c4aed87`](https://github.com/bobs-org/bob-cli/commit/c4aed87ad94afc80f7508ef21754067236db23bc) | feat(capture)!: leave notes filed in their task's birth minute unstamped | [bob-cli-y6.12](bob-cli-y6.12.md) | 2026-12-15 05:41:23 EST |
| bob-plugins | [`bob-plugins@1b03da7`](https://github.com/bobs-org/bob-plugins/commit/1b03da71532d1de351ce5cd170e7b725a97a647b) | feat(tasks): leave notes finished in their task's birth minute unstamped | [bob-cli-y6.12](bob-cli-y6.12.md) | 2026-12-15 05:42:17 EST |
| bob-cli | [`5d567bb`](https://github.com/bobs-org/bob-cli/commit/5d567bb966e1803fadfd4cdeefd3bda123d1d985) | feat(tasks): place witnessed closed\_at minutes in the close-field pair | [bob-cli-y6.10.1.1](bob-cli-y6.10.1.1.md) | 2026-12-15 06:06:05 EST |
| bob-cli--plans | [`bob-cli--plans@c01e1ce`](https://github.com/bobs-org/bob-cli--plans/commit/c01e1ce04f3f4201d8ab0b8a645244254031f5ea) | chore(plans): mark rust\_birth\_writers done after bob-cli-y6.9.1 lands | [bob-cli-y6.9.1](bob-cli-y6.9.1.md) | 2026-12-15 06:54:23 EST |
| bob-cli | [`4d965c3`](https://github.com/bobs-org/bob-cli/commit/4d965c3f3a1d1700bb8d34846d4296b0b8ecb299) | feat(capture)!: stamp capture closes with the draft minute | [bob-cli-y6.10.1.2](bob-cli-y6.10.1.2.md) | 2026-12-15 07:03:14 EST |
| bob-cli | [`de1feca`](https://github.com/bobs-org/bob-cli/commit/de1fecac68c49d86255e6725cf4177198db85da2) | feat(projects)!: stamp project cascades and task merges with one closed\_at minute | [bob-cli-y6.10.1.3](bob-cli-y6.10.1.3.md) | 2026-12-15 08:17:45 EST |
| bob-cli | [`c1cbd7b`](https://github.com/bobs-org/bob-cli/commit/c1cbd7b8253f146214cc38053e71597d2f95468e) | docs: show closed\_at in capture-syntax close examples and drop a phantom witness-table writer | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2026-12-15 08:49:03 EST |
| bob-cli--plans | [`bob-cli--plans@9d5a016`](https://github.com/bobs-org/bob-cli--plans/commit/9d5a0162a32bce55d22868e23edb5fe35da59565) | chore(plans): mark rust\_close\_writers done after the bob-cli-y6.10.1 landing | [bob-cli-y6.10.1](bob-cli-y6.10.1.md) | 2026-12-15 08:49:55 EST |
| bob-plugins | [`bob-plugins@3644128`](https://github.com/bobs-org/bob-plugins/commit/3644128e6e0d7087e977e349a5bfb23aff5592d3) | fix(tasks): pin split birth minutes and keep companions out of Pomodoro clock labels | [bob-cli-y6](README.md) | 2026-12-15 09:17:38 EST |
| bob-cli--plans | [`bob-cli--plans@9d40fba`](https://github.com/bobs-org/bob-cli--plans/commit/9d40fba7eeb4f7861b30034ad085a36d2410daf4) | chore(plans): mark task\_birth\_close\_minutes done after bob-cli-y6 landed | [bob-cli-y6](README.md) | 2026-12-15 09:18:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.1][1] | Need epic notes and context | 1 |
| read-by | [agent:bob-cli-y6.10.1.land][2] | Check active parent epic notes for existing DISCOVERED ISSUE entries before filing y6.10.1 follow-ups | 1 |
| read-by | [agent:bob-cli-y6.11.1.land][3] | Check existing notes before recording discovered issues from the y6.11.1 landing | 2 |
| read-by | [agent:bob-cli-y6.3][4] | Need epic context and sibling phases | 1 |
| read-by | [agent:bob-cli-y6.6][5] | Need epic notes and sibling phases | 1 |
| read-by | [agent:bob-cli-y6.7][6] | Need epic context and sibling phases | 1 |
| read-by | [agent:bob-cli-y6.9.1.land][7] | Check remaining phases and notes to route y6.9.1 follow-ups causally tied to the task-minutes epic | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.10.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.7/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.9.1.land/README.md

<!-- sase:referenced-by:end -->
