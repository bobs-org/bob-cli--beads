# Bead: bob-cli-s9.13 — Real-Obsidian profiling harness and plugin performance budgets

[Bead Pages](../README.md) / [bob-cli-s9](README.md) / bob-cli-s9.13

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1i8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1i8.md) · **Assignee:** `bob-cli-s9.13` · **Size:** large
**Created:** 2026-11-30 10:22:04 EST · **Closed:** 2026-12-01 16:36:30 EST
**Plan:** [202611/bob\_obsidian\_mac\_latency.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/bob_obsidian_mac_latency.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | file:explicit:1823c1552158e1ea8cc7ed9a | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |
| related | file:explicit:1c3b94ef2ea57bb1b3d46e59 | handoff baseline for startup/editor/gesture/acceptance phases |
| related | file:explicit:53915efb9f2df6b038cbd37b | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |
| related | file:explicit:9a2ab6b9f8a32f962f8cfb76 | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |
| related | file:explicit:9a6ac033e191a03a2f5104b2 | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |
| related | file:explicit:b4247d85a1102092eee5f0f2 | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |
| related | file:explicit:b48176ab5bf6f92d4134f793 | handoff baseline for startup/editor/gesture/acceptance phases |
| related | file:explicit:f2b220c2d8558229a94a5ed2 | live-vault profiler baseline evidence that completes phase bob-cli-s9.13 |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

<!-- sase:links:end -->

## Description

perf-harness: in bob-plugins, profile real Obsidian under xvfb against a private scratch copy of the vault to attribute gesture cost by plugin, and add bundle-size ceilings and a synthetic-keystroke CPU budget to npm test.

## Notes

[2026-11-30T15:33:05Z · bob-cli-s9.13] Planning-only checkpoint: checked the phase notes and clean bob-plugins HEAD 460476d8; no prior implementation of this phase is present. Reused startup-smoke/CDP and CPU-test infrastructure in a validated three-phase child epic: profiler and budgets independently, then real-vault baseline evidence. The ledger harness currently omits ViewPlugin, so the new CPU gate must prove extension registration and update coverage. Athena Node 20.19.2 supports the existing CDP client with --experimental-websocket. No production files changed and the phase is not complete. Child-epic land must verify the evidence and epic-symbol cleanup before closing bob-cli-s9.13; never close bob-cli-s9.

[2026-11-30T16:50:29Z · 1ib--code] Dataview pills are on by Bryan's approved dataview_pills = restore decision: keep prettyRenderInlineFieldsInLivePreview true, measure plugin budgets with pills enabled, and do not turn them off as a performance lever without asking Bryan.

[2026-12-01T11:17:34Z · bob-cli-s9.13.1.land--9] LANDING CHECKPOINT (2026-12-01; bob-plugins HEAD 703b9ffa before the scratch-hotkey repair)

Validation review: monitor 94768c2md92p completed the exact sequence `npm run build; npm test; npm run validate; npm run docs:gen; BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11 npm run docs:check`. Recorded return codes were build=0, test=0, validate=0, docs_gen=0, docs_check=0. `npm test` reported unit 10,740 passed / 0 failed / 4 skipped and perf 30 passed / 0 failed; mounted docs check reported 449 passed / 1 skipped (font dependencies absent). `bob-cli-sc` note #2 already records the `docs/idle-agenda.md` link correction at bob-cli ba7339f2 and this full mounted docs-gate result.

Athena repeat attempt: exact command `node scripts/run-obsidian-perf-repeat.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --output-dir /tmp/obsidian-perf-repeat-20261201 --fixture-date 2026-12-01`, monitored as 0nnk5g7qv3gt. Source provenance was bob-plugins HEAD 703b9ffa. The load gate passed at 3.27, 3.80, and 3.39 (three checks; threshold <5). Matrix 1/2 began (10 samples, 3 warmups), then all-enabled failed at `quick-switcher-input`; diagnostics had bobPerf/app/vault/workspace true and href `app://obsidian.md/index.html`. Electron also logged `net::ERR_INTERNET_DISCONNECTED`. Root cause found in the read-only source hotkey check: copied `hotkeys.json` has `switcher:open` bound to an empty list, while the driver sends Ctrl+O. The output directory is empty; no matrix completed and no six report files or report-artifact refs exist. Monitor evidence: file:monitor-retained-log:0nnk5g7qv3gt and file:monitor-diagnostic-manifest:0nnk5g7qv3gt.

Repair now in the opened bob-plugins checkout: scratch config sets only `switcher:open` to Ctrl+O, preserves other source hotkeys, and reports the fixture override per scenario; it never edits the live vault. Updated validation docs describe the override. `git diff --check` and `node --test scripts/test-obsidian-perf.cjs` passed (39/39). Full build/test/validate/docs gates and the fresh two-matrix rerun are pending the staged monitor; no deployment or post-sync smoke has run.

Fidelity audit against current HEAD: the source now uses a real timed Quick Switcher key path with exact-target postconditions; Ctrl+Enter close; a fresh same-note Ctrl+S persistence check; one frozen comparison input; fail-closed source-dirty detection; Long Task occurrence timestamps; cold-start timing before renderer reload; a required Obsidian version; and managed-build overlay that preserves copied plugin settings. The synthetic editor gate now exercises production registration paths with document and viewport transitions and a 14 ms budget calibrated on three unchanged-tree runs. However, the previously published reports remain from plugin SHA 6bb804fd with pluginSourceDirty=true, Obsidian version null, unknown-only CPU attribution, editorExtensions/viewPluginFactory coverage false, and differing input/scenario fixture counts (7,722 vs 7,630; sourceDailyNoteFound=false). Current instrumentation still reports editorExtensions and viewPluginFactory incomplete. The new failed run does not replace those reports or establish the post-repair fidelity. Keep both landing beads open; do not mark plan:202611/obsidian_performance_harness.md done, deploy, or close bob-cli-s9.13.1 / bob-cli-s9.13 until the rerun, sanitized reports, remaining fidelity criteria, and deployment smoke pass. Leave bob-cli-s9 open.

[2026-12-01T12:32:05Z · bob-cli-s9.13.1.land--e] 2026-12-01 landing probe update: exact command `xvfb-run -a node --experimental-websocket scripts/obsidian-perf.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-01 --output /tmp/obsidian-perf-runtime-diagnostic-20261201-switcher-enabled-20s.json` ran under monitor tsbzsd0pv8r0 and exited 1 after 112254 ms. No JSON/Markdown report was published. The run advanced past the first open-today Quick Switcher gesture and failed at the later `task-closed` postcondition: bobPerf/app/vault/workspace were true; fixture task stayed open (`checkbox: space`, no completion field, persistedDone=false); editor remained focused at line 15. `sase monitor show tsbzsd0pv8r0 --diagnostics` reported no failed-stage diagnostics. Thus the prompt/input/target/focus gates for the first quick-switcher gesture passed, but report fields `switcherPluginEnabled` and `commandRegistered` remain unconfirmed. Ancillary Electron output included ERR_INTERNET_DISCONNECTED; the explicit failing postcondition was task close. Opened bob-plugins checkout is clean at 449f1cb0d230deb79291544b10cce9a560af2be1 (`fix(perf): allow Quick Switcher dispatch on large vaults`), so the 20s timeout fix has clean committed provenance. A key-event diagnostic rerun is staged as monitor x6rsb4f88ws3; its follow-up will inspect Ctrl+Enter delivery and continue only from the result. Full gates, repeat matrices, report publication, deployment, plan completion, and bead closure remain blocked pending a passing focused report and existing fidelity criteria, including incomplete editorExtensions/viewPluginFactory instrumentation.

[2026-12-01T12:33:02Z · bob-cli-s9.13.1.land--e] Instrumentation recheck against bob-plugins HEAD 449f1cb0: scripts/obsidian-perf-instrumentation.cjs wraps workspace.registerEditorExtension and counts registrations, but the census hard-codes activeInstances.editorViewPlugins as available=false and total=null. hookCoverage.viewPluginFactory initializes false and there is no factory hook or later assignment in this source. This leaves active editor plugin instances and factory coverage unattributed; it remains a report-fidelity blocker despite the registration-call counter.

[2026-12-01T12:45:50Z · bob-cli-s9.13.1.land--f] 2026-12-01 Ctrl+Enter diagnostic follow-up.

Exact failed probe: BOB_OBSIDIAN_PERF_KEY_DIAG=1 xvfb-run -a node --experimental-websocket scripts/obsidian-perf.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-01 --output /tmp/obsidian-perf-runtime-diagnostic-20261201-close-keydiag.json. Monitor x6rsb4f88ws3; exit 1 after 112898 ms; no report was published. It reached task-closed after the first Quick Switcher gesture. The task remained open with checkbox space, persistedDone=false, editor focused at line 15. Runtime captured Ctrl+Enter (key Enter, code Enter, ctrl=true) targeting .cm-editor; task-status-cycler was loaded, Vim mappings registered, Vim toggle present, Vim mode false. This confirms input delivery but the diagnostic did not expose the task command hotkey state.

Fix in bob-plugins scripts/obsidian-perf.cjs: CDP now supplies virtual key codes for named Enter (13) and End (35) keys, and failure diagnostics capture keyCode/which plus the task toggle command registration and effective hotkeys. Added a fake-CDP regression test. Exact checks: npm run build exit 0 (all generated plugin bundles unchanged); node --test scripts/test-obsidian-perf.cjs exit 0 (41/41); git diff --check exit 0.

Provenance blocker: obsidian-perf.cjs sourceDirty() reads git status --porcelain for the full checkout. The two harness files are currently modified, so any report from this uncommitted tree would record pluginSourceDirty=true and is not publishable under the approved source-fidelity criteria. No report was run after this edit. The clean-source focused rerun is to be staged for after host finalization commits this change, using a fresh output path.

Revalidate existing instrumentation: registerEditorExtension calls are counted, but active editor view-plugin instances remain unavailable and hookCoverage.viewPluginFactory remains false because no factory hook is installed. Package/docs gates, two-matrix repeat, six-report privacy/fidelity review, deployment smoke, plan completion, and bead closure are pending. Keep both landing beads open.

[2026-12-01T13:00:14Z · bob-cli-s9.13.1.land--g] 2026-12-01 focused close-probe follow-up.

Exact failed command: BOB_OBSIDIAN_PERF_KEY_DIAG=1 xvfb-run -a node --experimental-websocket scripts/obsidian-perf.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-01 --output /tmp/obsidian-perf-runtime-diagnostic-20261201-close-keycode.json
Monitor hp72amaavxkq / ToolRun 95cf7eae6f8bdd1963582bb32c967861 exited 1 after 114421 ms; no report was published. Runtime delivered Ctrl+Enter to the focused editor (Enter, keyCode=13, which=13), loaded task-status-cycler, and found task-status-cycler:toggle-task-open-done registered with Vim mode false. The intended marked t

… and 6514 more characters

## Dependencies

- **Blocks:** [bob-cli-s9.14](bob-cli-s9.14.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.15](bob-cli-s9.15.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.16](bob-cli-s9.16.md) ◐ · ⧖ 2026-11-30
- **Blocks:** [bob-cli-s9.18](bob-cli-s9.18.md) ◐ · ⧖ 2026-11-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) | [bob-cli-s9.13](bob-cli-s9.13.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ib--code][1] | Check current phase states and required guard-note targets before implementing the approved plan | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][2] | Reread parent phase scope and notes before completion | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--2][2] | Verify the parent phase notes, scope, and permitted closure | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--3][2] | Recheck phase parent scope and close criteria before closeout | 3 |
| read-by | [agent:bob-cli-s9.13.1.land--4][2] | Review parent bead scope and landing notes before finishing the profiler harness | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--5][2] | Need parent scope and landing notes | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--9][2] | Revalidate landing acceptance, prior profiler fidelity blockers, parent context, and the already reconciled docs issue | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--a][2] | Recheck landing bead and parent acceptance evidence after the second failed repeat | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--c][2] | Review the epic criteria and required evidence for the active bob-cli continuation | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--d][2] | Check parent epic criteria and required evidence for landing | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--f][2] | Record the exact status and prior evidence before appending the task-close probe failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--g][2] | Need current landing evidence before recording the failed focused probe | 1 |
| read-by | [agent:gm][3] | Map phase dependencies for breaking-change review | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ib.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm/README.md

<!-- sase:referenced-by:end -->
