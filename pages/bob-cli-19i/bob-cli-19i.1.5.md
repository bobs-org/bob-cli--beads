# Bead: bob-cli-19i.1.5 — Check the live queue and record the decision

[Bead Pages](../README.md) / [bob-cli-19i.1](bob-cli-19i.1.md) / bob-cli-19i.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-19i--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.md) · **Assignee:** `bob-cli-19i.1.5` · **Size:** small
**Created:** 2026-12-28 11:13:02 EST · **Closed:** 2026-12-28 23:42:39 EST
**Plan:** [202612/ref\_review\_group.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_review_group.md)

## Description

finish: compare the old and new queue read-only, confirm every machine runs the new code, and make the accepted memory edits.

## Notes

[2026-12-28T21:24:56Z · bob-cli-19i.1.5] Progress (2026-12-28 21:24Z):
(1) Settings check (Step 3, read-only): verified across athena, apollo, and mac that ~/.config/bob/config.yml sets both highlights.report_task_relation: closed after (line 152) and relations.close_after_labels: [closed after] (line 323). Verified bob relations list on all three hosts shows closed after (4 links, completes later, inverse closes, 0 undescribed). Verified bob ref create -d -P work -R work:work-1 sample.md in an isolated throwaway vault with the real config emits relate_to: closed after [[work#^work-1]] with zero warnings, and a QUESTION task keeps plain [[work#^ask-1]]. Zero gaps.
(2) Memory and docs (Step 4): applied only the accepted memory_records and memory_glossary edits (added decisions:ref-tasks-walk-after-review; marked decisions:review-walks-in-its-own-group and decisions:recurring-occurrences-walk-when-due superseded-in-part; updated glossary:task-freshness and glossary:morning-gtd-review-footer), ran sase memory init and bob-docs gen (also refreshing sase/memory/sase_beads.md and sase/task_types.json from current SASE templates). Verified bob-docs gen --check, bob-docs lint (0 errors), strict Zensical build (No issues found), bob-docs urls (329 pages OK), offline lychee links (125658 OK, 0 errors), edit-links (319 OK), search-smoke (150 OK), and pytest tools/docs/tests excluding tutorial/media (422 passed, 1 skipped). Also confirmed RF1-RF14 vectors are byte-identical between bob-cli and bob-plugins and both bob-plugins REF suites pass (29/29 Ledger Tools + 43/43 Navigation Hotkeys). Declaring these edits for commit with bead_action=keep.
(3) Host currency (Step 2): scripts/dev/bob-host-currency --commit 2249c1480 --plugin bob-ledger-tools=freshnessApplyRefOverlays --plugin bob-navigation-hotkeys=reviewClosingKeys reports athena behind on bob (0.10.0+334.g34d1ae7) and both plugins, apollo behind on bob (0.10.0+334.g34d1ae7; both plugins current), and mac behind on bob (0.10.0+335.gb2cb57c; both plugins current, Bob Mac Capture.app 0.1.0+1071.g1844618 already contains 1035dfcb). Staging a 24h weight-0 monitor to wait without updating any machine ourselves.
(4) Queue comparison (Step 1) and full docs-check deferred to monitor follow-up: apollo compile slot was held >13m by an unrelated sase_core LTO build with MemAvailable down to 7.8 GiB. Saved the exact pre-change schema-18 binary (bob 0.10.0+334.g34d1ae7) and comparison script at /home/bryan/.gemini/antigravity-cli/brain/a52bf01a-a9fa-45dd-84f7-93ab8f72c78c/scratch/ref-compare/ (bob-pre-rule-34d1ae7 and compare_queues.py) so the follow-up can run the blob-by-blob scratch vault comparison and BOB_BIN=<schema-19-bob> just docs-check cleanly (using the updated ~/.cargo/bin/bob if apollo has updated, or building once RAM clears), remove that scratch dir, record results, and close bob-cli-19i.1.5.

[2026-12-29T04:42:39Z · bob-cli-19i.1.5--1] Completed all finish-phase checks for plan:202612/ref_review_group.md (stale_refs = ref):
1. Read-only queue comparison (Step 1): extracted 10,892 text blobs (.md/.json/.jsonl/.yml/.yaml/.toml) from ~/bob HEAD (f7cd33c2) blob-by-blob via git cat-file --batch into $TMPDIR (never editing ~/bob) and compared pre-rule bob 0.10.0+334.g34d1ae7 (schema 18) vs bob 0.10.0+348.g7191b19 (schema 19) across three dates:
   - 2026-12-28 05:00:00: walk=15, decide=0; 12 rows moved to REF (new: 12); walks s agreed (15 due, 15 commitments, GMAIL first).
   - 2026-12-29 08:00:00: walk=92, decide=3 (matches live ~/bob counts); 17 rows moved to REF (new: 12, pending: 1, next: 4); walks s agreed (92 due, 86 commitments, PRE first). Confirmed ^ref-group-gtd stays in PENDING and REF regroups across base tiers with note grouping intact.
   - 2027-01-05 08:00:00: walk=112, decide=8; 18 rows moved to REF (new: 12, pending: 1, next: 4, rotten: 1); walks s commitments incremented 94 -> 95 per stale_refs = ref.
   Every row matched by (path, line) and differed only in rank and tier; walk/decide/state totals, non-REF tiers, non-s walks, today_walk, agent_walk, and gmail_tasks were identical. Removed temporary ref-compare and scratch vault directories afterward.
2. Host currency (Step 2): monitor mbvyzmw77809 exited 0 after 6h 13m 48s; live scripts/dev/bob-host-currency --commit 2249c1480 --plugin bob-ledger-tools=freshnessApplyRefOverlays --plugin bob-navigation-hotkeys=reviewClosingKeys confirmed all three hosts current without updating any machine directly:
   - athena: bob 0.10.0+348.g7191b19 (>= 2249c1480), both REF plugin markers current.
   - apollo: bob 0.10.0+348.g7191b19 (>= 2249c1480), both REF plugin markers current.
   - mac: bob 0.10.0+347.gadea154 (>= 2249c1480), both REF plugin markers current, and Bob Mac Capture.app 0.1.0+1073.g68a854b (newer than 1071.g1844618 containing 1035dfcb).
3. Close-after settings (Step 3, read-only): verified across athena, apollo, and mac that ~/.config/bob/config.yml sets highlights.report_task_relation: closed after and relations.close_after_labels: [closed after], bob relations list reports closed after with 0 undescribed, and isolated scratch-vault bob ref create emits relate_to: closed after for work tasks and plain links for QUESTION tasks. Zero gaps.
4. Accepted memory edits & docs (Step 4): landed commit 676f54067 on origin/master with only the authorized memory_records (decisions:ref-tasks-walk-after-review plus partial supersessions on decisions:review-walks-in-its-own-group and decisions:recurring-occurrences-walk-when-due) and memory_glossary (glossary:task-freshness, glossary:morning-gtd-review-footer) edits plus regenerated AGENTS.md, CLAUDE.md, memory indexes, and docs. Verified lint (0 errors), generated drift, strict Zensical build, published URLs (329 OK at commit time; on this 8-commits-behind checkout only 3 subsequently published pages differ), offline lychee (125,658 OK), edit-links (319 OK), search-smoke (150 OK), plus with BOB_BIN=~/.cargo/bin/bob: bob-docs tutorial passed, bob-docs media --check byte-stable, and full pytest tools/docs/tests (449 passed, 1 skipped). Confirmed sase bead epic-symbols bob-cli-19i.1.5 is empty.

## Dependencies

- **Depends on:** [bob-cli-19i.1.1](bob-cli-19i.1.1.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19i.1.2](bob-cli-19i.1.2.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19i.1.3](bob-cli-19i.1.3.md) ✓ · ⧖ 2026-12-28
- **Depends on:** [bob-cli-19i.1.4](bob-cli-19i.1.4.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-19i.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-19i.1.5.md) | [bob-cli-19i.1.5](bob-cli-19i.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`676f540`](https://github.com/bobs-org/bob-cli/commit/676f5406788660f41c4dd978606e961160b023ec) | docs(memory): record the REF walk group and update review glossary entries | [bob-cli-19i.1.5](bob-cli-19i.1.5.md) | 2026-12-28 16:30:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-19i.1.4][1] | Need prior phase notes for the ledger phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-19i.1.4/README.md

<!-- sase:referenced-by:end -->
