# Bead: bob-cli-18w.1.12 — Follow one link through the whole trip

[Bead Pages](../README.md) / [bob-cli-18w.1](bob-cli-18w.1.md) / bob-cli-18w.1.12

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.bob-cli-18w.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.bob-cli-18w.plan.md) · **Assignee:** `bob-cli-18w.1.12` · **Size:** medium
**Created:** 2026-12-27 13:49:19 EST
**Plan:** [202612/nested\_block\_ids.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/nested_block_ids.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:87a37b0ea412965ded28eb6c | attached via sase artifact create --bead |

<!-- sase:links:end -->

## Description

round-trip: add a real-Obsidian test that follows one pasted link before promoting, after promoting, and after bringing it back, in one note and across two, and fix what it finds.

## Notes

[2026-12-28T02:59:50Z · bob-cli-18w.1.12] Linux desktop Obsidian via Xvfb and CDP passed the original split and both round trips in an isolated vault. All 12 clicks landed on the unique expected rows, the local bytes matched, both IDs picked up -1 in work.md and kept it on return, and guarded Undo restored all Markdown files. Also verified the cross-note CLI trip offline. The attached ZIP contains the JSON report and 18 light/dark screenshots of Bring back, Send, and Live Preview marks. No mobile Obsidian runtime was available here, so mobile rendering and tap navigation remain untested.

[2026-12-28T03:05:32Z · bob-cli-18w.1.12] PROPOSED FOLLOW-UP: Stabilize template config watcher test — corroborates bob-cli-18w.1.9 note 3. Node 20.19.2 cancels scripts/test-task-templates-store.cjs:225 with a pending promise as the event loop drains on both a clean caef84ee export and this tree. The watcher uses persistent: false.

[2026-12-28T03:05:38Z · bob-cli-18w.1.12] PROPOSED FOLLOW-UP: Add synthetic editor typing measurements to bob-cli-w5 — scripts/test-editor-update-cpu-performance.cjs:2285 missed 12.5 ms on athena at 14.25 ms on the clean caef84ee export and 13.14 ms in npm test. The benchmark covers Ledger Tools and Chips.

[2026-12-28T03:09:32Z · bob-cli-18w.1.12] PROPOSED FOLLOW-UP: Confirm bob-cli-18x — test-ledger-tools-task-tags.cjs:180 expects the old #agent description but bob now prints “Hand to a SASE agent · links it into today”. Same mismatch on clean caef84ee and this branch with the workspace CLI built.

[2026-12-28T03:09:43Z · bob-cli-18w.1.12] PROPOSED FOLLOW-UP: Corroborate bob-cli-18w.1.9 note 5 on intermittent Ledger Tools agent-mark timing — test-ledger-tools-task-link-agent-marks-performance.cjs passed on the first npm test, then the keystroke rebuild took 30.4 ms in run 952196531db8619a75eadae5baa79996. Both base caef84ee and this tree passed in isolation.

## Dependencies

- **Depends on:** [bob-cli-18w.1.10](bob-cli-18w.1.10.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.4](bob-cli-18w.1.4.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.5](bob-cli-18w.1.5.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [bob-cli-18w.1.9](bob-cli-18w.1.9.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-18w.1.12](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-18w.1.12/README.md) | [bob-cli-18w.1.12](bob-cli-18w.1.12.md) | 0 |
