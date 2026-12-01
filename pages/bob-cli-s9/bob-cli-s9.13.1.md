# Bead: bob-cli-s9.13.1 — Real-Obsidian profiling and plugin performance budgets

[Bead Pages](../README.md) / [bob-cli-s9.13](bob-cli-s9.13.md) / bob-cli-s9.13.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-s9.13](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.md) · **Assignee:** `bob-cli-s9.13.1.land`
**Created:** 2026-11-30 10:34:24 EST · **Closed:** 2026-12-01 16:36:30 EST
**Plan:** [202611/obsidian\_performance\_harness.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/obsidian_performance_harness.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:1823c1552158e1ea8cc7ed9a | attached via sase artifact create --bead |
| related | file:explicit:53915efb9f2df6b038cbd37b | attached via sase artifact create --bead |
| related | file:explicit:9a2ab6b9f8a32f962f8cfb76 | attached via sase artifact create --bead |
| related | file:explicit:9a6ac033e191a03a2f5104b2 | attached via sase artifact create --bead |
| related | file:explicit:b4247d85a1102092eee5f0f2 | attached via sase artifact create --bead |
| related | file:explicit:f2b220c2d8558229a94a5ed2 | attached via sase artifact create --bead |

_Plus 16 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/obsidian_performance_harness.md

<!-- sase:links:end -->

## Description

Measure real Obsidian gestures by plugin on an isolated vault copy, enforce bundle and editor CPU budgets, and publish the baseline needed to complete bob-cli-s9.13.

## Notes

[2026-12-01T01:29:25Z · bob-cli-sa.land] DISCOVERED ISSUE: the synthetic editor-update CPU gate (scripts/test-editor-update-cpu-performance.cjs, added by bob-cli-s9.13.1.2) is load-sensitive and fails on unchanged trees. Proposed by bob-cli-sa.3 (note #2: typing best 2.60 ms vs 2.5 ms; clean base reproduced 2.64 ms). Bob-cli-sa land agent on apollo 2026-12-01 at load average ~15: bob-plugins f488a4c8 failed 3/3 standalone runs (typing best 3.80-3.93 ms CPU vs 2.5 ms budget), then in an interleaved 3-round comparison pre-epic 87f352b5~1 failed 3/3 (2.80, 2.88, 3.89 ms), epic-end ddf02135 failed 1/3 and passed 2/3, f488a4c8 failed 1/3 and passed 2/3. The failure does not track any code change, so the 2.5 ms budget (max baseline x1.25) has too little headroom for shared-host load; consider CPU-time normalization, more samples, or a load-aware budget.

[2026-12-01T07:24:39Z · bob-cli-s9.13.1.land] LANDING AUDIT / FOLLOW-UP TRIAGE (bob-cli d3bb205c; bob-plugins bacf5d52): Read this epic and all three children, every note, approved plan plan:202611/obsidian_performance_harness.md, both published baseline artifacts (file:explicit:b48176ab5bf6f92d4134f793 and file:explicit:1c3b94ef2ea57bb1b3d46e59), governing decisions, and source/commit history from 34945683 through 6bb804fd. The epic is NOT ready to close. No epic-symbol entries exist today.

Every distinct child PROPOSED FOLLOW-UP outcome: (1) bob-cli-s9.13.1.1 #1 public quick-switcher opens: retained as required epic repair; current openNote always uses leaf.openFile. (2) same note close-task writer fidelity: retained as required epic repair; closeGesture falls through two 20s waits to editor.setValue, so a checkbox postcondition does not prove Ctrl+Enter. (3) same note profiler documentation: addressed by 96266bed and subsequent validation.md edits; repair tale must correct the now-documented deviations, no separate task. (4) same note deployment retry: addressed by bob-cli-s9.13.1.3 #5/#6 sync (3 copied, 31 unchanged), no separate task. (5) bob-cli-s9.13.1.3 #2/#4/#5 walk/selection stalls: retained as epic repair, including internal jumpToDueTask fallback and readiness checks; repeated proposals merged. (6) same notes smoke parent linger: retained as epic-owned lifecycle repair; inspect spawn/error/timer and process-group teardown rather than assuming unref alone is correct. (7) same notes docs-check /idle-agenda/: used sase_new_task, searched CI tasks across statuses and last-week tasks, and reviewed active epics. Existing bob-cli-sc is the duplicate; ba7339f2 already replaced the bad mention with docs/reference/mac-capture/idle-agenda.md. Added source-resolution evidence to bob-cli-sc without a misleading fresh-failure +1; no new task and no full docs-gate pass claimed. (8) bob-cli-s9.13.1.3 #5 second unchanged run/summary: retained as missing REQUIRED baseline evidence, not deferred to a task. All repeated occurrences have these outcomes. No unrelated proposal remains untriaged.

Additional epic defects from source/evidence: installManagedPlugins removes copied data.json settings (isolated synthetic reproduction: managedSettingsPreserved=false); sourceDirty invokes git status --no-optional-locks (exit 129 unknown option) and therefore reports dirty on clean trees; saveGesture sends Ctrl+S on the other note then checks already-autosaved daily content; coldProcessLaunchMs includes renderer reload; Long Tasks use observer delivery-window labels rather than occurrence timestamps; baseline has zero plugin CPU buckets (all work lands in unknown/core/gc/idle), null Obsidian version, and different scenario fixture fingerprints after midnight (7629 vs 7630 Markdown files). Scenarios copy the live source independently instead of one frozen input. CPU workload calls ledger factories rather than capturing their actual registration; document and selection never change, listeners swallow exceptions, and nearly all named hotspots produce zero decorations (including the bank fixture). The pre-existing epic note about load-sensitive CPU budgets remains unaddressed.

Verification here: node --test scripts/test-obsidian-perf.cjs scripts/test-plugin-bundle-budgets.cjs passes 25/25; node --test scripts/test-editor-update-cpu-performance.cjs passes 2/2 (typing best 1.84 ms, cursor best 8.81 ms on athena Node 20.19.2). Passing tests do not establish missing fidelity. No just check-full was run.

Post-start integration reviewed: 13 non-epic bob-plugins commits since 34945683 include retired-plugins.json (749e4eee), cabinet focus/ladder and new -0/-- keys, frozen MOVED grammar (9569c9e0), day ribbon settings (f488a4c8), and period charts (bacf5d52). Retired plugin inventory should be reused; preserve copied plugin settings and current cabinet rendering/Dataview pills rather than weakening them. Current bundle ceilings cover all 12 builds without increases; shared startup/CPU helpers have no intervening diffs. Later bob-cli scan/cache/reconcile/tick/MOVED changes add no harness consumer, but rerun with a pinned real Bob binary and reproducible config. Governing cabinet and release decisions are preserved; parent sync_interval=s60, walk_marks_lazy=yes and dataview_pills=restore remain unchanged. A medium repair tale will own implementation, repeated evidence, and normal closeout of this epic plus parent PHASE bob-cli-s9.13; neither is closed now.

[2026-12-01T11:17:30Z · bob-cli-s9.13.1.land--9] LANDING CHECKPOINT (2026-12-01; bob-plugins HEAD 703b9ffa before the scratch-hotkey repair)

Validation review: monitor 94768c2md92p completed the exact sequence `npm run build; npm test; npm run validate; npm run docs:gen; BOB_CLI_DIR=/home/bryan/.local/state/sase/workspaces/bobs-org/bob-cli/bob-cli_11 npm run docs:check`. Recorded return codes were build=0, test=0, validate=0, docs_gen=0, docs_check=0. `npm test` reported unit 10,740 passed / 0 failed / 4 skipped and perf 30 passed / 0 failed; mounted docs check reported 449 passed / 1 skipped (font dependencies absent). `bob-cli-sc` note #2 already records the `docs/idle-agenda.md` link correction at bob-cli ba7339f2 and this full mounted docs-gate result.

Athena repeat attempt: exact command `node scripts/run-obsidian-perf-repeat.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --output-dir /tmp/obsidian-perf-repeat-20261201 --fixture-date 2026-12-01`, monitored as 0nnk5g7qv3gt. Source provenance was bob-plugins HEAD 703b9ffa. The load gate passed at 3.27, 3.80, and 3.39 (three checks; threshold <5). Matrix 1/2 began (10 samples, 3 warmups), then all-enabled failed at `quick-switcher-input`; diagnostics had bobPerf/app/vault/workspace true and href `app://obsidian.md/index.html`. Electron also logged `net::ERR_INTERNET_DISCONNECTED`. Root cause found in the read-only source hotkey check: copied `hotkeys.json` has `switcher:open` bound to an empty list, while the driver sends Ctrl+O. The output directory is empty; no matrix completed and no six report files or report-artifact refs exist. Monitor evidence: file:monitor-retained-log:0nnk5g7qv3gt and file:monitor-diagnostic-manifest:0nnk5g7qv3gt.

Repair now in the opened bob-plugins checkout: scratch config sets only `switcher:open` to Ctrl+O, preserves other source hotkeys, and reports the fixture override per scenario; it never edits the live vault. Updated validation docs describe the override. `git diff --check` and `node --test scripts/test-obsidian-perf.cjs` passed (39/39). Full build/test/validate/docs gates and the fresh two-matrix rerun are pending the staged monitor; no deployment or post-sync smoke has run.

Fidelity audit against current HEAD: the source now uses a real timed Quick Switcher key path with exact-target postconditions; Ctrl+Enter close; a fresh same-note Ctrl+S persistence check; one frozen comparison input; fail-closed source-dirty detection; Long Task occurrence timestamps; cold-start timing before renderer reload; a required Obsidian version; and managed-build overlay that preserves copied plugin settings. The synthetic editor gate now exercises production registration paths with document and viewport transitions and a 14 ms budget calibrated on three unchanged-tree runs. However, the previously published reports remain from plugin SHA 6bb804fd with pluginSourceDirty=true, Obsidian version null, unknown-only CPU attribution, editorExtensions/viewPluginFactory coverage false, and differing input/scenario fixture counts (7,722 vs 7,630; sourceDailyNoteFound=false). Current instrumentation still reports editorExtensions and viewPluginFactory incomplete. The new failed run does not replace those reports or establish the post-repair fidelity. Keep both landing beads open; do not mark plan:202611/obsidian_performance_harness.md done, deploy, or close bob-cli-s9.13.1 / bob-cli-s9.13 until the rerun, sanitized reports, remaining fidelity criteria, and deployment smoke pass. Leave bob-cli-s9 open.

[2026-12-01T12:32:04Z · bob-cli-s9.13.1.land--e] 2026-12-01 landing probe update: exact command `xvfb-run -a node --experimental-websocket scripts/obsidian-perf.cjs --vault /home/bryan/bob --executable /snap/obsidian/current/app/obsidian --bob-binary /home/bryan/.cargo/bin/bob --scenario all-enabled --runs 1 --warmups 0 --fixture-date 2026-12-01 --output /tmp/obsidian-perf-runtime-diagnostic-20261201-switcher-enabled-20s.json` ran under monitor tsbzsd0pv8r0 and exited 1 after 112254 ms. No JSON/Markdown report was published. The run advanced past the first open-today Quick Switcher gesture and failed at the later `task-closed` postcondition: bobPerf/app/vault/workspace were true; fixture task stayed open (`checkbox: space`, no completion field, persistedDone=false); editor remained focused at line 15. `sase monitor show tsbzsd0pv8r0 --diagnostics` reported no failed-stage diagnostics. Thus the prompt/input/target/focus gates for the first quick-switcher gesture passed, but report fields `switcherPluginEnabled`

… and 35170 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-s9.13.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md) | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 16 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b9f2168`](https://github.com/bobs-org/bob-plugins/commit/b9f21686245a22bd97d2b6f33bbd6d2a883cb340) | feat(perf): repair Obsidian profiler and repeat harness | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:03:01 EST |
| bob-plugins | [`bob-plugins@9a9b795`](https://github.com/bobs-org/bob-plugins/commit/9a9b7957ffe31f162b20afbc5fceb2c7c87eafe1) | fix(perf): wait for quick-switcher result to settle | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:18:57 EST |
| bob-plugins | [`bob-plugins@2b9fb27`](https://github.com/bobs-org/bob-plugins/commit/2b9fb2747b704cf7c61b51b4a479b87eb4860b4c) | fix(perf): verify quick-switcher query before selection | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:27:22 EST |
| bob-plugins | [`bob-plugins@da8152b`](https://github.com/bobs-org/bob-plugins/commit/da8152b77488ce8c9686baebac5c0ac5d6af17b8) | fix(perf): diagnose synthetic Obsidian gesture routes | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:45:09 EST |
| bob-plugins | [`bob-plugins@4a263bc`](https://github.com/bobs-org/bob-plugins/commit/4a263bc96aa2ac8217f5c8594ef49db96d19dada) | fix(perf): forward opt-in smoke key diagnostics | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 04:54:36 EST |
| bob-plugins | [`bob-plugins@703b9ff`](https://github.com/bobs-org/bob-plugins/commit/703b9ffae2f096a44ac3d6ef8e00f07eb0b8e8ed) | fix(perf): bind Ctrl+Enter in profiler fixture | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 05:04:05 EST |
| bob-plugins | [`bob-plugins@4004379`](https://github.com/bobs-org/bob-plugins/commit/40043799e8226b532022f4b9612130ce439dc8e6) | fix(perf): make scratch Quick Switcher binding deterministic | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 06:20:59 EST |
| bob-plugins | [`bob-plugins@040c360`](https://github.com/bobs-org/bob-plugins/commit/040c360a2b5a0d44458992d3e72e3b5b61f98769) | fix(perf): add Quick Switcher runtime diagnostics | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 06:57:32 EST |
| bob-plugins | [`bob-plugins@8e7cf97`](https://github.com/bobs-org/bob-plugins/commit/8e7cf978d728e45dc9875426e138827824c52bb4) | fix(perf): enable switcher in scratch vault | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 07:12:00 EST |
| bob-plugins | [`bob-plugins@449f1cb`](https://github.com/bobs-org/bob-plugins/commit/449f1cb0d230deb79291544b10cce9a560af2be1) | fix(perf): allow Quick Switcher dispatch on large vaults | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 07:22:08 EST |
| bob-plugins | [`bob-plugins@2df14ea`](https://github.com/bobs-org/bob-plugins/commit/2df14ea9239ec40a38a84000d076146fe7c5261e) | fix(obsidian-perf): send virtual key codes for named keys | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 07:47:21 EST |
| bob-plugins | [`bob-plugins@1bae5e9`](https://github.com/bobs-org/bob-plugins/commit/1bae5e950da0e49a1ba5bbcadf3447eaa94a6a99) | fix(perf): seed the task-close hotkey in scratch vaults | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 08:03:31 EST |
| bob-plugins | [`bob-plugins@c1246c0`](https://github.com/bobs-org/bob-plugins/commit/c1246c04f594fc4aaeb0c6c0bea0ceb15493ecf4) | fix(perf): record concurrent live-vault edits instead of failing the profile | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 09:05:48 EST |
| bob-plugins | [`bob-plugins@156169c`](https://github.com/bobs-org/bob-plugins/commit/156169c9ecf2ec292925f95ff290bd4121591573) | fix(perf): share one step budget between profiler input and postcondition | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 10:38:24 EST |
| bob-plugins | [`bob-plugins@4518975`](https://github.com/bobs-org/bob-plugins/commit/4518975a97c61428de5cd1e3dc14013b435df167) | fix(perf): probe plugin source dirtiness outside the profiler sandbox | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 13:35:47 EST |
| bob-cli--plans | [`bob-cli--plans@f0f7a84`](https://github.com/bobs-org/bob-cli--plans/commit/f0f7a841b443decce7d03a9e298608427e5d7ba2) | chore(plans): mark obsidian performance harness plan done | [bob-cli-s9.13.1](bob-cli-s9.13.1.md) | 2026-12-01 16:38:25 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.13.1.1--2][1] | Reread parent epic design and remaining child-phase constraints before closing only bob-cli-s9.13.1.1 | 3 |
| read-by | [agent:bob-cli-s9.13.1.2][2] | Need parent epic plan and governing decisions | 1 |
| read-by | [agent:bob-cli-s9.13.1.3--1][3] | Need parent epic DECISIONS and remaining evidence contract | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--1][4] | Reread assigned landing bead scope and notes before completion | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--2][4] | Verify the child epic scope, notes, symbols, and close criteria | 3 |
| read-by | [agent:bob-cli-s9.13.1.land--3][4] | Recheck child acceptance and remaining scope before closeout | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--4][4] | Review child bead scope and landing notes before finishing the profiler smoke | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--5][4] | Need child epic notes and unresolved landing scope | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--9][4] | Revalidate landing acceptance, prior profiler fidelity blockers, parent context, and the already reconciled docs issue | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--a][4] | Recheck landing bead and parent acceptance evidence after the second failed repeat | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--c][4] | Review the landing bead's acceptance criteria and prior evidence before proceeding with the focused profiler failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--d][4] | Check current acceptance criteria and prior evidence before continuing the landing task | 2 |
| read-by | [agent:bob-cli-s9.13.1.land--f][4] | Record the exact status and prior evidence before appending the task-close probe failure | 1 |
| read-by | [agent:bob-cli-s9.13.1.land--g][4] | Need current landing evidence before recording the failed focused probe | 1 |
| read-by | [agent:bob-cli-sa.land][5] | Check existing notes about the editor-update CPU gate before recording a discovered issue | 2 |
| read-by | [agent:gm.f0][6] | Follow-up risk review: these sub-phases were created after the first report; check for new breakage risk | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.1.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.13.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.3.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.13.1.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.gm.f0/README.md

<!-- sase:referenced-by:end -->
