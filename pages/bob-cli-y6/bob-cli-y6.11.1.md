# Bead: bob-cli-y6.11.1 — Plugin writers stamp witnessed births and closes

[Bead Pages](../README.md) / [bob-cli-y6.11](bob-cli-y6.11.md) / bob-cli-y6.11.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y6.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-y6.11.md) · **Assignee:** `bob-cli-y6.11.1.land`
**Created:** 2026-12-15 00:53:32 EST · **Closed:** 2026-12-15 02:47:32 EST
**Plan:** [202612/plugin\_instant\_writers.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/plugin_instant_writers.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/plugin_instant_writers.md

<!-- sase:links:end -->

## Description

Every bob-plugins gesture that births a task or closes one writes the gesture's own minute as `[created_at::]` or `[closed_at::]` beside Tasks' unchanged date, through the bob-ledger-tools `taskInstants` placer, so the date marks show `+ 19:15` / `✓ 19:42` / `⊘ 08:03`; every reopen strips `closed_at`; recurring lines, other-day writes, and reconstructions stay date-only; then deploy with `bob plugins sync`.

## Notes

[2026-12-15T07:47:32Z · bob-cli-y6.11.1.land] Land verification (bob-plugins be303867, bob-cli d1f1583a). Read all 3 phases and their 9 notes and reviewed the epic commits (bob-plugins 29081149, ef888b18, be303867; bob-cli docs f76b4714, 62d36598, d1f1583a). The source matches each phase note:
- The instant-writer twin (cycler 023, nav 017) and the close twin (022/016) are byte-identical across plugins (cmp).
- getTaskInstantsApi (v>=1, all members) and getWitnessClock are in place.
- Births: O fixed template; promote (single edit, kept only when the resolver reads M back); the #task snippet; Task Split plus the req carry; project seed (non-task child bullets and req seeds through place). Per reversal_minute=date_only, the reversal is untouched and the witness table lists it under reconstructions.
- The close twin strips closed_at on every set and clear, then places only a witnessed, non-recurring minute. All close writes go through taskCloseSet: the cycler local fallback and transcluded closes, completeTaskLineText, offer-close Done, relation complete (gesture stamp), and every planTaskCancelBatch caller (counted, decay, relation, roll, offer-close API) with placeInstant.
- Tasks-command follow-up (199f) is wired into applyTasksCommandAndMaybeStamp before the freshness stamp.
Gates rerun by the lander: bob-plugins npm ci + npm test exit 0 (unit 12405 pass / 0 fail of 12411; perf 48/48 incl. bundle budgets); npm run docs:check pass; bob-cli just docs-check pass. No fragment exceeds 1000 lines. scripts/plugin-bundle-budgets.json is unchanged by the epic. No Cargo.toml or CHANGELOG.md edits (bob-cli commits are docs only). Shared fixtures: every vectors.json (task_split, task_cancel, offer_close, relation_complete, mail_close, req_close) is byte-identical to bob-cli master. The bob-plugins task_cancel and relation_complete README.md files are intentional mirror-provenance notes, unchanged by this epic.
Deploy: athena ~/bob main.js/manifest/styles for task-status-cycler, bob-navigation-hotkeys, and bob-ledger-tools are byte-identical to HEAD. apollo (cycler/ledger-tools 42810051, nav 22e43ec8) and the Mac (15221d09) predate the epic and still need `bob plugins sync`.
Integration: the only drift since the epic started is bob-cli f79b2674 (bob agents bind, Rust). Its link_slot walks task_fields::all_inline_fields, so a created_at/closed_at run stays trailing. Nothing to update; no bob-plugins commits landed after the epic.
Follow-up triage:
(1) y6.11.1.1#1 same-note Task Split rollback: root cause confirmed in node (the staged text keeps \n, so getTrailingBlockId returns null and the anchor is null). Pre-existing since 0e8c70b7f, so filed as bob-cli-ye (bug, small, ready).
(2) y6.11.1.1#2 promote date-only beside an existing Tasks field: plan-prescribed, documented fallback, not a defect. Recorded as DISCOVERED ISSUE on active epic bob-cli-y6.
(3) y6.11.1.1#3 trim the word-capped bob-ledger-tools/bob-navigation-hotkeys reference pages: declined. Neither page shows any birth-line bytes, so nothing is stale; the writers are listed in bob-cli docs/task-instants.md Rollout and docs/task-status-cycler.md.
(4) y6.11.1.1#4 fixture README drift: declined. The vectors are byte-identical, and the bob-plugins READMEs are deliberate provenance notes naming the copied bob-cli commit (ff1a24cc, 06dcd543).
(5) y6.11.1.2#1 Rust/JS closed_at strip-on-every-set parity and a shared minute fixture: DISCOVERED ISSUE on bob-cli-y6 (phase y6.10 owns the Rust side).
(6) y6.11.1.2#2 counted-range per-row clock: DISCOVERED ISSUE on bob-cli-y6. Each row's minute is its own write minute, and the date was already sampled per row before this epic.
Phase 3 recorded no follow-ups. Its note that scripts/test-obsidian-task-settle-undo.cjs fails identically on the clean base (a live Obsidian e2e that is not part of npm test) was not filed: the failure is environmental (Obsidian exits before the scratch vault opens) and is not caused by this epic.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-y6.11.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md) | [bob-cli-y6.11.1](bob-cli-y6.11.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@3fca9a5`](https://github.com/bobs-org/bob-cli--plans/commit/3fca9a5edf8560428c8a017d34bfb84ae2f2db4d) | chore(plans): mark plugin\_instant\_writers done after landing bob-cli-y6.11.1 | [bob-cli-y6.11.1](bob-cli-y6.11.1.md) | 2026-12-15 02:48:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y6.11.1.1][1] | Need parent epic context | 1 |
| read-by | [agent:bob-cli-y6.11.1.3][2] | Need epic context and notes from sibling phases | 1 |
| read-by | [agent:bob-cli-y6.11.1.land][3] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-y6.land][4] | Need nested child epic scope, children, and landing notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.3/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.11.1.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y6.land/README.md

<!-- sase:referenced-by:end -->
