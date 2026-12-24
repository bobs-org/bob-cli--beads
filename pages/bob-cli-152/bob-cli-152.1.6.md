# Bead: bob-cli-152.1.6 — Completion rows that say what will happen

[Bead Pages](../README.md) / [bob-cli-152.1](bob-cli-152.1.md) / bob-cli-152.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-152.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-152.plan.md) · **Assignee:** `bob-cli-152.1.6` · **Size:** medium
**Created:** 2026-12-23 14:47:57 EST · **Closed:** 2026-12-24 07:48:31 EST
**Plan:** [202612/transfer\_tasks\_into\_notes\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/transfer_tasks_into_notes_1.md)

## Description

menu: bob-cli feat(capture) making every row in the `>` slot name its outcome, and making album rows pick an existing record instead of starting a new one.

## Notes

[2026-12-24T12:47:45Z · bob-cli-152.1.6] For phase .7 (Mac), what `capture-complete` now sends after `>`: (1) `consequence` is on route, record_target, and section rows; show it as written. It is `⤵ becomes a note`, `🔗 link` (every source is a reading), `↪ move`, `already here`, `pick a record ›`, or `⤵ becomes a note · creates ## X`; notebook notes after `@lab+` say `⤵ becomes a note beneath [[lab#^id]]`. (2) Album rows insert `question/` with no space, are labelled `❓ Questions`, and have continuation.next_missing_field=false, so re-request completion for the record menu. (3) Record rows have no `continuation`: the address is finished, so end the slot. (4) A section row that would be created has creates=true. (5) A near-miss section returns no creation row; the refusal is in `warnings`. (6) The Mac builds its own "New question" rows in CaptureRecordRouteCache (Sources/CaptureCore/CaptureRecordPresentation.swift, used by CapturePanelModel.swift near line 31938). After `>` it must use the rows from Bob instead. Rows off a `>` line are byte-identical to before. Grammar stays 62.

[2026-12-24T12:47:52Z · bob-cli-152.1.6] PROPOSED FOLLOW-UP: `sase tool run check` failed once in the bob-obsidian --lib tests and the failing test is unknown — run 3b92522ee31aec1952e6e6fa5e24e9c3 (2026-12-24, apollo) exited 101 with `1 target failed: -p bob-obsidian --lib`, but its retained log starts after the library tests, so no test name survives. The same tree then passed --lib four times (once at 6 threads, three times at 16) and passed the full gate in run cbd1a1bec30f8179a36444be1800ccf6. Likely a flaky library test; keeping the start or the FAILED lines of long gate logs would name it next time.

[2026-12-24T12:48:00Z · bob-cli-152.1.6] PROPOSED FOLLOW-UP: a partial destination after `>` gets a hint for a note that does not exist — `@dev+noodle > @l` warns "type + to merge into a task in l" although no note is named l. Older than this phase. The hint should wait until the route resolves.

[2026-12-24T12:48:08Z · bob-cli-152.1.6] PROPOSED FOLLOW-UP: `<` merge-in lines still offer album rows that start a new record — `New task < @q` lists `❓ New question · 1`, inserts `question/ `, and starts field entry, though a `<` source must be an existing task. This phase pinned those rows as unchanged because its scope was the `>` slot.

[2026-12-24T12:48:15Z · bob-cli-152.1.6] PROPOSED FOLLOW-UP: docs/reference/json-capture.md has no room left under its 6000-word lint cap — this phase had to trim nearby sentences to add one, and the next added word fails `just docs-check`. Split the page or raise the cap.

[2026-12-24T12:48:31Z · bob-cli-152.1.6] After `>`, every destination row says what choosing it does, album rows open their records, and record rows finish the address. Verified on the tree rebased onto 4d991f3b2: `sase tool run check` passed (run cbd1a1bec30f8179a36444be1800ccf6: 11279 library and 5788 CLI tests, 56 suites). An earlier run of the same tree failed once in the library tests and did not reproduce; see the follow-up note. `just docs-gen`, `just docs-check`, and `just check-scripts` pass. New CLI tests dry-run each section row they accept and compare it with what the merge does, and pin rows off a `>` line byte for byte. Latency against 2a46f5689 on a vault clone, bench_capture p50: complete-transfer-record 20.5 -> 20.7 ms and complete-transfer-section 12.7 -> 14.5 ms (+13.5%) at 40 runs; at 11 runs the section lane read +22.4% and all other lanes stayed within 12%. A reading source, which no lane covers, adds about 4 ms (section menu 13.0 -> 17.3 ms).

## Dependencies

- **Depends on:** [bob-cli-152.1.5](bob-cli-152.1.5.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [bob-cli-152.1.7](bob-cli-152.1.7.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-152.1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.6/README.md) | [bob-cli-152.1.6](bob-cli-152.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`72f190e`](https://github.com/bobs-org/bob-cli/commit/72f190ee6feca7acd74a15add30b579607f97456) | feat(capture): say in each \`\>\` completion row what choosing it will do | [bob-cli-152.1.6](bob-cli-152.1.6.md) | 2026-12-24 07:49:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-152.1.6][1] | Confirm the close | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-152.1.6/README.md

<!-- sase:referenced-by:end -->
