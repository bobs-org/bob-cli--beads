# Bead: bob-cli-1ax.1 — Obsidian's task marks in the capture panel

[Bead Pages](../README.md) / [bob-cli-1ax](README.md) / bob-cli-1ax.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ax--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ax.md) · **Assignee:** `bob-cli-1ax.1.land`
**Created:** 2026-12-29 23:10:14 EST · **Closed:** 2026-12-30 22:33:08 EST
**Plan:** [202612/capture\_panel\_task\_marks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/capture_panel_task_marks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/capture_panel_task_marks.md

<!-- sase:links:end -->

## Description

Show the robot, state, machine and other fast Obsidian marks on capture panel task rows. Bob decides the marks and the app draws them. Keep capture within budget and make every new daily Task Link mark an explicit choice for the panel.

## Notes

[2026-12-31T03:33:08Z · bob-cli-1ax.1.land] Landed epic bob-cli-1ax.1 ("Obsidian's task marks in the capture panel"). All 9 phases (bob-cli-1ax.1.1 through bob-cli-1ax.1.9) are closed as done and every child note, commit, source module, and decision was audited.

VERIFIED
- Commits & code audited across all 3 repositories:
  - bob-cli: c7e905110 (.1.1 core: docs/task-link-marks.md#capture-panel, catalog.json, vectors.json, src/native/task_link_marks, capture-pomodoros --tasks agenda marks + agent-link title cleanup + bench_capture agenda lane), f81555772 (.1.5 parity: decisions:capture-leans-toward-obsidian-marks), da0cc5ce4 (.1.8 planning_marks: bob walks -f json link_marks for 🔓 unblocked and 🔑 frees + 32 shared walks_cases + docs/task-link-marks.md unknown-kind drawing rule), 7e1173acd (.1.3 pickers: agent marks on capture-complete task pickers, scoped Go To, and capture-related using shared agent-note-facts v2 and dependency-task-facts v5 with zero extra agent-note reads on unchanged warm inputs), 525aa8ab5 (.1.2 previews: PreviewMarks across ledger rows with link_range, pre-change close/start/toggle/link/complete/offer/unblocked/still-blocked rows, and final staged task_blocks/preview_rows/task_line/project_note rows).
  - bob-plugins: 61e1fd2a (.1.5 parity: byte-identical catalog.json and vectors.json copies, scripts/test-ledger-tools-task-link-marks-parity.cjs covering all 76 vectors, fragments.json widget discovery + unlisted-provider failure test + combined draw order, docs/agent-chips.md Mac entry), 4386d105 (.1.8 planning_marks: refreshed vectors.json and 8/8 walks_cases parity against plugin 🔓 and 🔑 models). Verified catalog.json and vectors.json remain byte-identical across bob-cli and bob-plugins and deployed ~/bob/.obsidian/plugins/bob-ledger-tools/main.js matches bob-plugins master.
  - bob-mac-capture: 024170fd (.1.4 mac_agenda: CaptureTaskMark decoding, shared TaskMarksView robot Shape + corner pips + @machine + narrow shedding + visible-panel then.at timer + VoiceOver, landed macOS CI run 52730163094 green), cc72d506 (.1.9 mac_planning_marks: WalkAttentionSnapshot link_marks decoding and non-blocking same-day merge onto open non-embedded agenda rows, landed macOS CI run 52811467873 green), a219a1d1 (.1.7 mac_pickers: agent marks on 34 pt picker and 22 pt Similar Tasks rows, single-robot agent_ids match display, fallback label search, landed macOS CI run 52846122380 on direct child 0da1bdfd green), b4fd9de6 (.1.6 mac_previews: before/after marks around link_range on Pomodoro block diff rows and after titles on preview cards, task/section blocks, and offers, landed macOS CI run 52877109045 green).
- NO COMMIT audit: bob-cli-1ax.1.2 Note #1 ("NO COMMIT (unexplained): ended at --mon-2 stopped") was fully recovered from Note #2's previews-rescue.diff, verified against all 5 phase acceptance items, and landed in 525aa8ab5 by bob-cli-1ax.1.2--2. No other child bead had a NO COMMIT note.
- Decisions audit: record_direction = yes honored; f81555772 edited only decisions:capture-leans-toward-obsidian-marks (and generated memory/docs indexes), and no other epic commit touched sase/memory/.
- Cross-surface & Mac bench verification:
  - Real vault (~/bob, read-only, bob 0.10.0+381.ge013df2): verified matching agent marks across capture-pomodoros --tasks (16 marked rows) and capture-complete ':' (44 marked of 731 rows); ~/bob git status remained clean.
  - Controlled fixture vault (read-only, bob 0.10.0+381.ge013df2): verified identical running (robot+dot+@apollo+then.at), needs_you (robot+ask+accent pill+@athena), and review (robot+check+good+@hypnos) marks and stripped display titles across agenda, x!2 close card, and ':' picker; verified completed task drops its robot on next-Pomodoro ledger rows while carried tasks keep theirs; verified bob walks link_marks emits both 🔓 unblocked and 🔑 frees.
  - Mac subprocess bench on hypnos (read-only over SSH, installed CI build bob 0.10.0+381.ge013df2 on /Users/bbugyi/bob, scripts/dev/bench_capture -w 2 -r 20 -o agenda): p50 166.7 ms, p95 183.4 ms, max 186.4 ms, 44,628 stdout bytes (byte-identical across all 20 runs, 20 rows, 38.9 MiB peak RSS).
  - Unverified: interactive installed-app Scripts/capture-perf-report signposts (picker 100 ms first paint and 150 ms settled preview) because agents may not run just install on hypnos (tracked on bob-cli-tq).
- Symvision: sase bead epic-symbols bob-cli-1ax.1 returned no --epic-symbol entries (bob-cli has no just symvision recipe).

INTEGRATION
Audited all post-start commits across bob-cli (c7e905110..094292b5e), bob-plugins (0c887da1..1316a688), and bob-mac-capture (a700d495..d4ce0b80):
- 9567cb60e (owning machine in bob agents) cleanly shares MachineRouting in src/native/agents/ownership.rs.
- db8562c65 / 0c887da1 (agent_starts and moving complete labels): PreviewMarks covers relation_completes rows.
- 2cd482289 / 00fa9166f / a700d495 (indented %sase: recipe lines): verified live that a new #agent task with an indented `%sase:athena #plan` line emits `@athena` (`hue: blue`) on preview_rows[0].marks.
- 3e40f4ec4 / 441694a1 / 2a588094 / 84acdfee / e3eda07ca (bob-cli-1aq agent_ids search and closed-match counter): integrated in .1.3 (7e1173acd) and .1.7 (a219a1d1).
- 18778a709 / b4a19f1f / 0da1bdfd (bob-cli-1ar capture-split and Ctrl-G Return): orthogonal split/submit flow using standard preview/capture pipeline.
- 13d76bf76 (bob-cli-1au.1.1 capture-draft -t/-a and capture-related -e): verified live that capture-related -e excludes the copied task while preserving agent marks and stripped titles on remaining matches.
- e013df267 / 8c4a4e3f / 1316a688 (bob-cli-1aw zero-length past Pomodoros x=name0): verified live that `x=build0~0850 @bob:rev` attaches pre-close agent marks to pomodoro_past.close.tasks, and b4fd9de6 landed on top of 8c4a4e3f in bob-mac-capture.
- 02962796 (menu bar capacity colors) and d4ce0b80 (picker filter caret-at-end): orthogonal UI changes, no conflict.
- Script suites verified green: python3 -B scripts/dev/test_bench_capture.py (27/27) and bob-mac-capture just check-scripts (199/199). No source edits were needed.

FOLLOW-UP DISPOSITIONS
- Filed ready task beads:
  - bob-cli-1bd (task(bug), large): strip raw [[agents/…|🤖 …]] wikilinks from remaining capture preview card display titles (from bob-cli-1ax.1.6 Note #1).
  - bob-cli-1be (task(flake), small): fix synchronous focusedRowID waitUntil race in BobMacCaptureTests.SimilarTasksActionsTests.testFocusingStaleRowFiresOneImmediateLaneCall (from bob-cli-1ax.1.7 Note #4).
  - bob-cli-1bf (task(feature), large): compute deferred keep-moving (⏭) link marks via a batched successor pass in bob walks for the capture panel agenda (from bob-cli-1ax.1.8 Note #1).
- Corroborated existing task beads (+1):
  - bob-cli-13t (+1 from bob-cli-1ax.1.1 Note #1: bench_capture full live cache copy).
  - bob-cli-12i (+1 from bob-cli-1ax.1.3 Note #2: opt-in -O picker payload over 300 KB budget, (( now 362,351 B).
  - bob-cli-18x (+1 from bob-cli-1ax.1.5 Note #1 and bob-cli-1ax.1.8 Note #3: bob-plugins task-tags #agent fallback description mismatch).
  - bob-cli-10f (+1 from bob-cli-1ax.1.5 Note #1: bob-plugins task-tags 300 s cargo ETIMEDOUT under cold compile).
  - bob-cli-12q (+1 from bob-cli-1ax.1.5 Note #1 and bob-cli-1ax.1.8 Note #2: task-status-cycler today-links late-opening pane flake and --test-name-pattern isolation failure).
  - bob-cli-w5 (+1 from bob-cli-1ax.1.5 Note #1 and bob-cli-1ax.1.8 Note #3: synthetic editor CPU typing/cursor budget miss under apollo load).
  - bob-cli-tq (+1 from bob-cli-1ax.1.7 Note #3: owner-assisted installed-app Scripts/capture-perf-report first-paint and settled-preview session).
- Declined proposals:
  - bob-cli-1ax.1.1 Note #2 (run scripts/dev/bench_capture -o agenda on the Mac): declined as a separate task because it was measured directly on hypnos during this landing (p50 166.7 ms, p95 183.4 ms, 44,628 B, 20 rows on installed bob 0.10.0+381.ge013df2).
  - bob-cli-1ax.1.4 Note #1 (align docs/task-link-marks.md unknown-kind rule with epic plan): declined because phase bob-cli-1ax.1.8 commit da0cc5ce4 already updated docs/task-link-marks.md lines 193-196 to match the epic plan and app behavior.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-1ax.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1ax.1.land/README.md) | [bob-cli-1ax.1](bob-cli-1ax.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@fe65a66`](https://github.com/bobs-org/bob-cli--plans/commit/fe65a665d116136917712bd2bebf3344567152f9) | docs(plans): mark capture\_panel\_task\_marks epic plan done | [bob-cli-1ax.1](bob-cli-1ax.1.md) | 2026-12-30 22:36:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-1aq.1.1][1] | Sibling epic touches the same rows; need its landing state | 1 |
| read-by | [agent:bob-cli-1aq.1.land][2] | Check the state of the marks epic that shares these rows | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1aq.1.land/README.md

<!-- sase:referenced-by:end -->
