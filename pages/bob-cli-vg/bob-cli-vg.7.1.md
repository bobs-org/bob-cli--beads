# Bead: bob-cli-vg.7.1 — Change Parent in Bob Refs

[Bead Pages](../README.md) / [bob-cli-vg.7](bob-cli-vg.7.md) / bob-cli-vg.7.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) · **Assignee:** `bob-cli-vg.7.1.land`
**Created:** 2026-12-07 03:43:21 EST · **Closed:** 2026-12-07 19:53:59 EST
**Plan:** [202612/refs\_change\_parent.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/refs_change_parent.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/refs_change_parent.md

<!-- sase:links:end -->

## Description

Bob Refs can preview and apply a reference parent change through Bob's existing command, refresh the selected reference, and offer an offline move-back action.

## Notes

[2026-12-07T15:07:33Z · bob-cli-vg.6.1.land] DISCOVERED ISSUE: bob-cli master e4db0e78 (SASE_BEAD bob-cli-vg.7.1.2, 'docs(glossary): mention Change Parent card in ref panel') edits only sase/memory/glossary/ref-panel.md and does not regenerate docs/reference/glossary.md. Reproduction (2026-12-07 15:06Z, bob-cli-vg.6.1.land): bob-plugins 'npm run docs:check' against a managed bob-cli clone at e4db0e78 passes lint, then fails 'docs-check: generated drift — out of date: docs/reference/glossary.md (run just docs-gen)'. The same gate passed at 1ee82527. Impact: every just docs-check / plugin docs:check on master is red until 'just docs-gen' output is committed; this blocks sibling landings (bob-cli-vg.6.1). Fix: run just docs-gen on master and commit docs/reference/glossary.md before closing bob-cli-vg.7.1.2. No task created: causal owner is this active epic.

[2026-12-07T15:42:59Z · bob-cli-vg.7.1.land] LANDING AUDIT / FOLLOW-UP TRIAGE: Read this epic note #1, all three notes on bob-cli-vg.7.1.1, all seven notes on bob-cli-vg.7.1.2, both approved plans, and parent phase bob-cli-vg.7. Collected zero PROPOSED FOLLOW-UP entries. No new unrelated task or corroboration is warranted: the phase-2 support-cache harness and completed move-back footer failures are fixed in 89511f58; dispatch/discovery delays are superseded by exact-SHA macOS CI success. Independently confirmed run 47849020065 for 89511f58851c337fa9376b307f94aea8713deeb8 and all required macOS job steps through the GitHub API. Audited 5408dc51 and 89511f58 source, protocol/reducer/panel tests, argv and Rust report compatibility. Reviewed post-start Mac 5cdf1490 scoped Highlights-save scans and bob-cli e2753506, 95e69689, f159d8e1, and 1ee82527; both repos still equal origin/master after fresh fetch. The scoped-scan JSON and parent-resolution integration are retained; the reparent/queued-scan lifecycle still needs regression coverage and repair. Reproduced note #1 with bob-docs gen --check, regenerated only docs/reference/glossary.md, and confirmed generated-content check passes. This fix will be committed by this turn finalizer. No full file-change gate is claimed yet; the repair tale runs just check and docs gates. Both epic-symbols queries (this epic and bob-cli-vg.7) are currently empty. Remaining work is caused by this epic, not follow-up tasks: running move-back can be dismissed and lose its completion; direct/menu actions omit its busy guard; operation scope can cross a configuration change; old offers survive rename/removal or a partial later move; timeout refresh depends on a visible watcher; canceled preview cleanup can erase a replacement worker; matching-report destination and focus-aware close-key checks are incomplete. The keyboard table and full approved Mac performance record also need completion. A medium tale will repair these and perform this epic and parent-phase closeout itself, without waiting for its own final commit. Current epic and parent phase deliberately remain open.

[2026-12-07T16:48:29Z · bob-cli-vg.7.1.land] LANDING REPAIRS (pre-snapshot CI): Implemented remaining Change Parent lifecycle defects in bob-mac-capture. Frozen write scope, isMutationBusy across keyboard/menu/direct paths, Esc/q consume during running apply/move-back, hidden completion replay, destination-validated preview/apply, preview worker ownership token, Highlights-save scan coalescing that re-queues if a write is admitted, timeout/partial refresh without auto-retry, and obsolete move-back retirement on rename/removal/partial apply. Link to Today serializes on the shared write lane.

Checks: athena just portable-check 3184 tests / 1 skip / 0 fail (Swift 6.0.3). Isolated Mac scratch Scripts/bundle.sh green then Scripts/typecheck-tests.sh PASS (BobMacCaptureTests, InstallHelper, CaptureCore, RefsCore); scratch deleted. Linked just docs-check pass (keyboard 5997 / refs 6000 / protocol 6000). bob-cli just docs-gen, just docs-check, just check pass. No just check-full. No new memory edits or CLI flags. Glossary Ref Card/Panel Change Parent text already present at bob-cli 532d6606.

Performance: this tale did not change ranking or File-under. Cited 7.1.1 Linux diagnostic vs parent of 5408dc51: File-under one-letter p95 150.7ms -> 2.9ms at 1000; reparent rank p95 1.4ms at 1000 / 0.35ms at 250. Cited 7.1.2 Mac release local-filter p95 2.1ms@1000 / 4.6ms@4000 (budget 16ms). Warm first-open goal 16ms / ceiling 100ms and settled-preview 150ms remain; lifecycle repairs add no per-keystroke process. Mutation timing stays separate.

Follow-up disposition: zero original PROPOSED FOLLOW-UP entries; all audit defects above are repaired here. No unrelated task created. macos-ci-check snapshot of this dirty tree is the remaining closeout gate; do not close bob-cli-vg.

[2026-12-08T00:53:59Z · bob-cli-vg.7.1.land--c] Change Parent in Bob Refs is verified and complete.

Lifecycle and integration: portable reparent protocol, destination ranking, and card reducer (bob-cli-vg.7.1.1, 5408dc51) plus AppKit wiring (bob-cli-vg.7.1.2, 89511f58) landed on origin/master. Landing repairs on bob-mac-capture origin/master 03afdc5c cover frozen write scope, isMutationBusy across keyboard/menu/direct paths, Esc/q during apply/move-back, hidden completion replay, destination-validated preview/apply, lock-protected ReparentPreviewSlot ownership, Highlights-save scan coalescing, timeout/partial refresh without auto-retry, obsolete move-back retirement, and analysis-loop worker tokens so a cancelled Start preview cannot steal the next pending request.

Local checks: Athena just portable-check 3184 tests / 0 failures. Mac scratch bundle.sh and Scripts/typecheck-tests.sh PASS (XCTest stub typecheck); scratch copies removed. just docs-check and just check passed on the repair tale. Glossary Change Parent text regenerated at bob-cli 532d6606.

Snapshot macOS CI (monitor 7amrq8k5w9yc, Scripts/macos-ci-check exit 0): run https://github.com/bobs-org/bob-mac-capture/actions/runs/47953026090 snapshot SHA b47291ab of HEAD 03afdc5c (trees identical). macOS 26 SwiftPM Lint Swift formatting, Build, Test, Bundle, Verify plist and signature, Launch smoke test, and Install and reinstall all green. Upload test hang samples and launch-smoke diagnostics skipped after success.

CI retries that produced this green: testPreviewWorkerOwnershipSurvivesDismissAndReopen failed on GCD-hop (1deffac6 / 2fk2cnezyefj), detached-worker (7e612584 / e2w24qfys906), Task-identity hop (d7aa74a6 / 573gm38sgf42), and lock-flag (0c7bbcd9 / sxtjj706cahb) then passed on the lock-slot tree; testQueuedHighlightsSavesMergeAcrossReparent passed from that retry onward; testClearingSettledStartPreviewRestoresCachedAgendaImmediately failed on 7110b903 (d934zmz74ety, cancelled analysis loop stole the replacement Start preview) and passed on the analysis-loop token/restore/restart fix. Infra-only misses (a4eaq1azse3d discovery timeout; k8hg06rxc3wj no-runner cancel 47905434793) did not edit Swift.

Performance (unchanged by lifecycle repairs): 7.1.1 File-under one-letter p95 150.7ms -> 2.9ms at 1000; reparent rank p95 1.4ms at 1000 / 0.35ms at 250. 7.1.2 Mac local-filter p95 2.1ms@1000 / 4.6ms@4000 (16ms budget).

Follow-up: zero original PROPOSED FOLLOW-UP entries; all landing-audit defects resolved in this epic; no unrelated task created. Post-audit drift: bob-mac-capture equals origin/master at 03afdc5c; this bob-cli workspace is behind origin/master by unrelated bob-cli-vf 011c2dc5 (selected-PDF scan isolation) and 781fa172 (v0.8.0). Do not close bob-cli-vg.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md) | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 11 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`532d660`](https://github.com/bobs-org/bob-cli/commit/532d660633bed46e089d1bec68f618d12814078d) | docs(refs): regenerate Change Parent glossary entry | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 10:44:12 EST |
| bob-mac-capture | [`bob-mac-capture@57c9e88`](https://github.com/bobs-org/bob-mac-capture/commit/57c9e8867a157eac6c52d8c8fbc84601ca68a763) | fix(mac-capture): keep Change Parent writes across hide and scan | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 11:50:08 EST |
| bob-mac-capture | [`bob-mac-capture@f628ba5`](https://github.com/bobs-org/bob-mac-capture/commit/f628ba563d41b880104297def8a97b8ba767e918) | fix(mac-capture): admit Change Parent writes before scan queue | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 12:37:54 EST |
| bob-mac-capture | [`bob-mac-capture@9effd5e`](https://github.com/bobs-org/bob-mac-capture/commit/9effd5ea0974b1137d8da7c4259ee24220fcaebf) | fix(mac-capture): drain Change Parent previews on MainActor | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 13:32:25 EST |
| bob-mac-capture | [`bob-mac-capture@d7aa74a`](https://github.com/bobs-org/bob-mac-capture/commit/d7aa74a6ebdef1fc06b0b2c1cdf4788c1cd1416a) | fix(mac-capture): keep Change Parent preview handle by Task identity | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 14:43:47 EST |
| bob-mac-capture | [`bob-mac-capture@7e61258`](https://github.com/bobs-org/bob-mac-capture/commit/7e612584ab63889ed96f824626304bb644e46ddc) | fix(mac-capture): detach Change Parent preview worker from MainActor | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 16:03:08 EST |
| bob-mac-capture | [`bob-mac-capture@1deffac`](https://github.com/bobs-org/bob-mac-capture/commit/1deffac60fd6b044ab6429213680c0df6cbe01c2) | fix(mac-capture): hop Change Parent preview handle on the main queue | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 16:52:28 EST |
| bob-mac-capture | [`bob-mac-capture@0c7bbcd`](https://github.com/bobs-org/bob-mac-capture/commit/0c7bbcd98ee5ec3dec6b14f42476ae4a39c58104) | fix(mac-capture): lock Change Parent preview worker retirement | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 17:33:07 EST |
| bob-mac-capture | [`bob-mac-capture@7110b90`](https://github.com/bobs-org/bob-mac-capture/commit/7110b9031a3004d9b833b93133d88a33a171a4be) | fix(mac-capture): slot Change Parent preview worker ownership | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 18:22:31 EST |
| bob-mac-capture | [`bob-mac-capture@03afdc5`](https://github.com/bobs-org/bob-mac-capture/commit/03afdc5c598cd3a10030e8d03a1ceacfb0cc8b2a) | fix(mac-capture): keep analysis loop ownership across clear-and-retype | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 19:20:56 EST |
| bob-cli--plans | [`bob-cli--plans@b782e21`](https://github.com/bobs-org/bob-cli--plans/commit/b782e21da4c691aa45b418dfcc8080febbc1be7f) | docs(plan): mark Change Parent in Bob Refs done | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 2026-12-07 19:56:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.land][1] | Need the epic scope for causal routing of glossary drift | 1 |
| read-by | [agent:bob-cli-vg.7.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-vg.7.1.land--c][2] | Reread land bead before closing after passing snapshot macOS CI | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md

<!-- sase:referenced-by:end -->
