# Bead: bob-cli-xq.2 — Capture stamps notes filed under existing tasks

[Bead Pages](../README.md) / [bob-cli-xq](README.md) / bob-cli-xq.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1md](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1md.md) · **Assignee:** `bob-cli-xq.2` · **Size:** medium
**Created:** 2026-12-13 14:53:35 EST · **Closed:** 2026-12-13 19:32:52 EST
**Plan:** [202612/note\_bullet\_datetimes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/note_bullet_datetimes.md)

## Previously Closed

> ↺ Closed 2026-12-13T23:16:21Z · done
>
> (none)
>
> Reopened 2026-12-13T23:35:13Z by an epic work preclaim

## Description

capture-stamps: stamp every top-level note that `bob capture` files under an existing task, skip tasks created in the same draft and Gmail wires, and update tests and docs.

## Notes

[2026-12-13T23:13:49Z · bob-cli-xq.2] BENCHMARK: Using scripts/dev/bench_capture (5 runs, 1 warmup, private cache) against the optimized local binary: dry-run-plain p50 11.3 ms, p95/max 12.5 ms (baseline installed CLI p50 11.229 ms, max 12.279 ms); dry-run-routed p50 12.6 ms, p95/max 14.0 ms (baseline p50 18.951 ms, max 19.001 ms). No regression above the 20% budget.

[2026-12-13T23:13:54Z · bob-cli-xq.2] PROPOSED FOLLOW-UP: Fix the clean-base docs-check published-URL obligation for https://bobs-org.github.io/date-marks/#stamps. just docs-check fails identically on this phase tree and detached clean HEAD at target/docs/docs/reference/plugins/bob-ledger-tools.md:353 because the published date-marks page has no #stamps anchor. Exact URL/anchor searches found no existing tracking bead.

[2026-12-13T23:16:21Z · bob-cli-xq.2] Implemented datetime stamps for eligible notes captured under existing tasks, including clips, drawers, project sections, backdated notes, and agent signatures; retained plain bytes for new-task notes and Gmail wires. Verified all 2,486 capture integration tests and full just check, ran docs-gen, and measured optimized dry-run p50 at 11.3 ms plain and 12.6 ms routed within budget. docs-check's published date-marks #stamps anchor failure reproduces on clean HEAD and is recorded as a proposed follow-up.

[2026-12-13T23:35:13Z · bob-cli-xq.2] STITCH FAILED: host finalization failed (CalledProcessError) for run 20261213145451 (bob-cli-xq.2); reopening this run's still-current done closes.
Repositories without landing proof: main (/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11; no landing marker).
Preserved commit-message paths: /home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11/.sase/finalizers/commit-message-3707503-1797203854708955970.txt.
Failure evidence: batch capture); Cabinet (property\\ncabinet, cabinet stack); Capture; Capture Alias (sigil alias); Capture Panel; Chapter\\nTask (chapter); Command Chip (run chip, bob-run); Command Mode (Bob Command Mode,\\ncommand sheet); Copy Chip (chip, copy card fence, bob-copy); Daily Headline (day\\nheadline) [superseded]; Day and Period Card (intentions card, intention card, day card,\\nperiod card); Day Strip (day stats); Event Ack (ack, unacked, event acknowledgement,\\ngcal ack); Event Task (event row, calendar task); Gap Note (noted gap, gap annotation);\\nGap Time (untracked time); Gmail Task (gmail task, email task); Inbox File (inbox note);\\nIntention (daily intentions, weekly intentions); Keep Streak (keeps); Leaf Project; Link\\nWalk (n walk, links walk, sibling walk); Mac Menu Bar Pomodoro Indicator (mac pom);\\nMerged Pomodoro (merged pomodoro, composite pomodoro, base type); Morning GTD Review\\nFooter (review footer); Note Bullet (task note, loose note, drawer note); Notebook\\n(notebook note); Notebook Card (notebook title card); Off-Clock Pomodoro (off-clock\\nsession, untracked pomodoro, untracked session); Period Note (weekly note, quarterly\\nnote, yearly note, all\\\\_time); Pomodoro; Project Card; Project Note (prj note); Project\\nNote Capture (project capture, project-note capture); Project Task (prj task); Property\\nCard (card family); Prose Card (prose title card); Prose Note (prose note, article\\nnote); Record Card (record sheet); Record Link; Record Note; Ref Card (reference card,\\nref title card); Ref Panel (Bob Refs, refs panel); Reference Note (ref note); Reference\\nTask (ref task); Root Card (vault root card); Root Note; Root Parent; Rotten Log (keep\\nlog); Route Scope (capture type filter, digit scope, scope digit); Schedule Log; Snoozed\\nTask (snooze, snoozed row, later-today task); Stats Dash (dash\\\\_stats); Stats Strip\\n(period strip, week strip, quarter strip, year strip); Successor Offer; Task Decay\\n(decay, decay ladder, decay card, step down); Task Dependency Link (task dep link, dep\\nlink); Task Drawer (drawer); Task Freshness (freshness); Task Link (task block link);\\nTask Mention (mention, text mention); Task Merge; Task Relation (relation, LINKS line,\\nLINKED FROM line); Task Requirement (req, task req); Task Split; Task Successor\\n(successor); Task Type (type, theme, pomodoro theme, pomodoro-theme); Top-Level Project\\n(top project); Track Card (track title card); Walker Footer (walk footer, lane footer,\\nlinks footer, bank footer); Work Log\\n\\n### Task Bead Types (task_types)\\n\\nEvery task bead can carry a `task_type` drawn from this project\'s catalog.\\n`sase bead task-type list` always shows the live catalog; read\\n`sase memory read task_types:<slug> -r \\"<why>\\"` for one generated type in full. This\\nnote is the generated, always-current snapshot of the agent-creatable types below.\\n\\n1. **Bug** (`bug`)\\n   - A defect an agent found while doing unrelated work, not an external tracker bug.\\n2. **CI failure** (`ci`)\\n   - A confirmed true test or lint failure you did not cause, not a flake.\\n3. **Feature** (`feature`)\\n   - An out-of-scope product or tooling idea that should not become a wish list.\\n4. **Flaky test** (`flake`)\\n   - A test that fails and then passes on an unchanged tree.\\n5. **Memory** (`memory`)\\n   - A sase memory note or skill that is out of date.\\n\\n#### File Discovered Work As Task Beads\\n\\nUnless your prompt explicitly forbids creating beads (epic phase workers, for example,\\nmust record `PROPOSED FOLLOW-UP:` notes on their own bead instead), you can and SHOULD\\ncapture discovered follow-up work as sase task beads. Before creating any task bead, you\\nMUST use `/sase_new_task`.\\n\\n<!-- sase-instructions bundle=ff7d5e676aab invocation=332a4866-c881-4b48-9982-695adc699baa -->\\n"', '-', '-c', 'project_doc_max_bytes=0', '-c', 'model_reasoning_effort="xhigh"']' returned non-zero exit status 1.
... truncated to last 4000 chars ...
... truncated to last 4000 chars ....
Evidence locations: /home/bryan/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202612/13/20261213145451; /home/bryan/.sase/projects/gh_bobs-org__bob-cli/rescue/202612/20261213T233511Z-ws11-main-1d2016cf1033/manifest.json.
Bead: bob-cli-xq.2
Close event: bob-cli-xq:000027:issue_closed:bob-cli-xq.2:c10661b5427244415c0cd039f9bec279aa9de6790376ca898537b6147e4850f6

[2026-12-14T00:32:41Z · bob-cli-xq.2] OBSOLETE FOLLOW-UP: note #2 (published date-marks #stamps anchor) needs no task bead. The anchor is now published and just docs-check passes every gate, including published URLs, on cbb309e5 plus this phase.

[2026-12-14T00:32:46Z · bob-cli-xq.2] BENCHMARK (final tree, 15 runs, release build vs installed 0.8.0): dry-run-plain p50 11.2 vs 11.3 ms, dry-run-routed 17.7 vs 18.0, dry-run-link 31.6 vs 32.2. Stamped path, 20 dry runs on the live vault: one note 46.0 vs 45.2 ms, eight notes 54.8 vs 52.1 ms. Within the 20% budget.

[2026-12-14T00:32:52Z · bob-cli-xq.2] Restored the rescued capture-stamps work that failed to land on a rebase conflict, reviewed it, and rebased it cleanly onto cbb309e5. Fixed on review: notes on a new project note's own child tasks in the same draft were wrongly stamped (now plain, regression test added); the stamp check no longer scans the original note unless this draft already changed it; task_blocks unit tests now pin exact stamped bytes and no longer read the host agent config; the contract section in docs/capture.md gained the backdating table and correct Task Split wording, and its examples show stamps. Verified on the merged tree: just check green (15,460 tests), just docs-check green, throwaway-vault end-to-end runs of the plan's scenarios, no epic-symbol leftovers.

## Dependencies

- **Depends on:** [bob-cli-xq.1](bob-cli-xq.1.md) ✓ · ⧖ 2026-12-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-xq.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.2/README.md) | [bob-cli-xq.2](bob-cli-xq.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`6b4b905`](https://github.com/bobs-org/bob-cli/commit/6b4b9054f77488bf0f49097a70d54920d7938e0b) | feat(capture): stamp notes added to existing tasks | [bob-cli-xq.2](bob-cli-xq.2.md) | 2026-12-13 19:33:48 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-xq.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-xq.2/README.md

<!-- sase:referenced-by:end -->
