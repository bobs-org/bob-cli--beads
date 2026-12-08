# Bead: bob-cli-vg.6.1 — Reference-side reparent gestures in Obsidian

[Bead Pages](../README.md) / [bob-cli-vg.6](bob-cli-vg.6.md) / bob-cli-vg.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) · **Assignee:** `bob-cli-vg.6.1.land`
**Created:** 2026-12-07 03:40:43 EST · **Closed:** 2026-12-07 20:34:17 EST
**Plan:** [202612/ref\_reparent\_obsidian\_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_reparent_obsidian_gestures.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | file:explicit:0bbfee99b39ae3f0aba98020 | attached via sase artifact create --bead |
| related | file:explicit:6dde190b64c1b611429c3b41 | attached via sase artifact create --bead |
| related | file:explicit:ffdc27c991ced35e6a9bdee9 | attached via sase artifact create --bead |

_Plus 17 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md

<!-- sase:links:end -->

## Description

Complete bob-cli-vg.6 with capability-gated reference reparent gestures, one shared home picker, and safe YAML parent-change offers.

## Notes

[2026-12-07T13:27:42Z · bob-cli-vg.6.1.land] FOLLOW-UP TRIAGE completed before remaining-work proposal using /sase_new_task: reviewed every child note. bob-cli-vg.6.1.1 #1 and .3 #2 are one write-safety defect: added +1 to bob-cli-vh with fresh 6c104d40 focused-run log (84/85 pass, only rename/dead Done 1 !== 0 fails), plus the phases pre-epic 72a70271 reproduction. .1 #2 and .3 #3 are one editor CPU budget issue: added +1 to bob-cli-um with accurately relayed phase measurements (34.89/34.55/35.56 vs 34.5); added DISCOVERED ISSUE corroboration to causally related calibration epic bob-cli-s9.19.7, whose .5 phase is active. .2 #1 scoped ScanContext compile break is already fixed in source by f159d8e1 (both contexts use build_on); recorded that outcome on causal epic bob-cli-vf and DECLINED a duplicate/new task. .2 #2 and .3 #1 real-Obsidian acceptance are explicitly required by this epics Integration section, so DECLINED external follow-ups: retain and implement them in the landing tale. All seven proposal entries have outcomes; no new task created. Searched tasks across statuses, swept recent ci/flake tasks, and inspected active epics with exact causal owners. Final close note must carry these dispositions.

[2026-12-07T13:28:47Z · bob-cli-vg.6.1.land] LAND AUDIT (2026-12-07): Read epic (no prior own notes), every note on .1/.2/.3, linked plan, parent phase bob-cli-vg.6, and all eight governing decisions. Audited bob-plugins commits 2138f159, 630aa882, 6c104d40 and actual 174c/d/e/f/g, 298v/w/m, 242e, 249v, 641b/640/682 implementations; audited primary 1ee82527 and glossary:ref-card. Service argv/online contract, candidate ranking, report adapter, capability gating, ordinary-task dispatch, and authorized glossary correction are present. However reported safety completeness is false: (A) refYamlOfferSeq has no production initialization; deleting the test fixtures artificial initialization makes first Done return stale-excursion with no modal. (B) queuePutBack runs while session.committing; deferred-apply probe restores and settles put-back before apply finishes, masking its result. YAML apply checks only file existence and still invokes the command after parent bytes change; it does not save affected task/destination buffers. propertyEditorYamlDoneAttempt ignores offered.ok and clears recovery state after conflicts. (C) picker SaveViews saves two divergent same-path buffers and returns ok; preview RelatedPaths reads report.repaired_files at the wrong level and leaves live task route endpoints without .md, missing affected files. Close during a deferred applied move yields one apply and zero refreshes. Revalidation precedes, rather than follows, awaited saves. (D) missing ledger API lets exact ref notes reach generic parent writer (probe genericOpened=1); managed-embed lookup checks only target Markdown file existence, accepts arbitrary-non-task block IDs. Modal key handlers are DOM-only rather than Obsidian scope routes; acceptance must verify all Esc aliases with focus outside the panel. These are epic-owned corrections, not follow-up tasks. Focused command after npm ci: node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-ref-reparent.cjs scripts/test-ledger-tools-ref-reparent-picker.cjs scripts/test-ledger-tools-ref-yaml-reparent-offer.cjs scripts/test-navigation-hotkeys-ref-reparent-dispatch.cjs scripts/test-ledger-tools-property-editor-write-safety.cjs -> 84/85, sole known bob-cli-vh failure. The passing tests mask these guards via stubbed initialization/results and do not supply the required real-Obsidian flow. No new just check or full plugin suite claimed. Remaining medium tale must repair these seams, add/run original integration acceptance, verify and deploy, then close this epic and only parent phase bob-cli-vg.6 in its own turn.

[2026-12-07T13:28:54Z · bob-cli-vg.6.1.land] POST-START INTEGRATION: inspected history since plan creation 2026-12-07T08:40:43Z (broader than first child commit) and fetched both origins. bob-cli at 1ee82527, plugins at 6c104d40; no newer origin commits, PR or branch merge pending. Non-epic bob-cli e2753506 scoped scan preserves parent_reverts beside scope; 95e69689 makes candidates read-only/lazy per ScanContext without changing capture-targets or reparent report; f159d8e1 fixes the two scoped constructors. Plugin drift 2e957a1d only fixes Gaps ghost-row fixture request keys/docs and does not need reparent routing. No separate integration edit needed for that drift; the guard failures in the preceding note remain epic work. Both sase bead epic-symbols bob-cli-vg.6.1 and bob-cli-vg.6 are empty; just --summary has no symvision recipe. Do not close or mark the epic plan done until the remaining tale passes its acceptance and closeout.

[2026-12-07T14:23:25Z · 1l4--code] Restyled Ctrl+Shift+- Change reference home picker (kind_groups=badges) in bob-plugins on top of 0fd09b57: 174e paint helpers (hue pip, basename, under-X meta, Area/Project/Inbox badge, current/sub-project chips, scroll-into-view), 298aa data-kind on the kind span only, ledger-tools styles for the bounded modal/rows/status/footer and parent-stage inline-flex gap, docs/bob-navigation-hotkeys.md, unit coverage in test-ledger-tools-ref-reparent-picker.cjs, and real-Obsidian look e2e scripts/obsidian-ref-reparent-picker-look-e2e.cjs. Look GO via TMPDIR=/tmp BOB_BIN=$cargo-target/debug/bob BOB_CLI_DIR=<bob-cli checkout> xvfb-run -a node --experimental-websocket scripts/obsidian-ref-reparent-picker-look-e2e.cjs -o /tmp/ref-reparent-picker-look (light/dark/scrolled PNGs). Deployed with bob plugins sync --no-pull -p bob-ledger-tools from this dirty descendant of 0fd09b57; host commit of the restyle follows. No headed groups. Did not close or change status of any bob-cli-vg* bead.

[2026-12-07T15:08:40Z · bob-cli-vg.6.1.land] LAND AUDIT 2 (2026-12-07 ~15:10Z, bob-cli-vg.6.1.land): The landing tale (plan 202612/ref_reparent_gestures_landing.md) committed bob-plugins e1cd8c29 (guards + acceptance harness, rebased onto 1l4 restyle 041e8f0c) but its coder closed nothing: it did not run real-Obsidian acceptance (apollo has no xvfb/Obsidian) and its just check was killed at a 9-min timeout. Findings: (1) e1cd8c29 left build:check red - 174e-plugin-ref-reparent-picker.js 1095 > 1000 lines after the rebase merge. FIXED by this lander: moved refReparentPickerSaveViews/VaultPath/AddReferencePaths/RelatedPaths verbatim into new fragment 174ea-plugin-ref-reparent-picker-paths.js (174e now 904); regenerated main.js is a pure block move; build:check + npm run validate pass; focused reparent/picker/YAML/dispatch/acceptance-harness/look suites 88/88; deployed with bob plugins sync -p bob-ledger-tools (vault previously lacked the restyle CSS; nav hotkeys already current). (2) Real acceptance on athena (clean bob-cli clone at 1ee82527, debug bob, xvfb-run + /snap Obsidian): runner NO-GO. FIXTURE_VAULT resolves outside every checkout (ENOENT .../tests/fixtures/ref_tasks/vault); with that patched locally, 4 flows FAIL (Ctrl+Shift+- no picker, managed-embed Ctrl+Shift+M no picker, Lives under no picker, old-binary 'must consume the gesture') because only bob-ledger-tools is installed in the scratch vault, and the 2 passing flows are vacuous (YAML flow never enters Source/Done or asserts; delayed-apply sets an unused window flag and never applies). Required acceptance therefore remains unfinished epic work. (3) refReparentPickerRefresh calls plugin.apiBurstRefresh, which exists nowhere in ledger-tools - a dead refresh hook. (4) Post-start drift: bob-plugins 0fd09b57 (burst-lane card refresh filtering) does not touch reparent routing; bob-cli e4db0e78 (bob-cli-vg.7.1.2) leaves docs/reference/glossary.md stale so docs:check fails generated drift - recorded as DISCOVERED ISSUE on bob-cli-vg.7.1 via /sase_new_task, no task created. Remaining work (2)+(3)+closeout is planned as a medium landing tale.

[2026-12-07T15:09:56Z · bob-cli-vg.6.1.land] FOLLOW-UP TRIAGE (land audit 2): re-read every note on .1/.2/.3 - no new PROPOSED FOLLOW-UP entries since note #1; all seven entries keep the outcomes recorded there (+1 bob-cli-vh; +1 bob-cli-um with DISCOVERED ISSUE on bob-cli-s9.19.7; .2 #1 fixed by f159d8e1, recorded on bob-cli-vf, task declined; real-Obsidian acceptance declined as external task because it is epic work). New discoveries: 174e line-limit break caused by the epic rebase -> fixed by this lander (174ea split), not a task; dead apiBurstRefresh hook caused by the epic -> planned in the remaining tale; bob-cli e4db0e78 glossary generated drift not caused by this epic -> /sase_new_task found no duplicate task and routed it as DISCOVERED ISSUE to causal active epic bob-cli-vg.7.1, no task created. Remaining work proposed as medium tale 'Prove reference reparent gestures in real Obsidian and land bob-cli-vg.6.1' (runs acceptance on athena, which has xvfb + Obsidian).

[2026-12-07T15:52:12Z · bob-cli-s9.19.7.land] DISCOVERED ISSUE (bob-cli-s9.19.7 land agent, 2026-12-07 ~15:50Z): bob-plugins master 48c26af1 (feat(ref-reparent): repair refresh and acceptance coverage, from bob-cli-vg.6.1.land) changed plugins/bob-ledger-tools/src/174e-plugin-ref-reparent-picker.js but did not regenerate main.js. npm run build:check now fails ('stale generated bundle: plugins/bob-ledger-tools/main.js'), so npm test and npm run validate are red on master. The committed and deployed main.js (sha256 16966f29..., from cb36bb34) still calls the dead plugin.apiBurstRefresh, and the TODAY_RELOAD_EVENT and schedulePlanBlockRerender repair is not deployed. Fix: npm run build, commit main.js, then bob plugins sync. The s9.19.7 landing did not regenerate it, to avoid colliding with this landing. Its remaining-work coder may regenerate it as part of its own build if this landing has not, and will note that if it does.

[2026-12-08T01:34:17Z · bob-cli-vg.6.1.land--o] Integrated validation is GO on bob-plugins source 4c8c38a50fe038d9dc2531e9843cacf9b

… and 1470 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md) | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 22 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e1cd8c2`](https://github.com/bobs-org/bob-plugins/commit/e1cd8c297ae61a2f693f70ff4e687692804f8a53) | feat(ref): finish safe reparent gesture guards and acceptance harness | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 09:31:29 EST |
| bob-plugins | [`bob-plugins@2293a17`](https://github.com/bobs-org/bob-plugins/commit/2293a177e1f1f738e3b70b8df3af2c8af80b00ff) | refactor(ledger-tools): split reparent picker path helpers under the fragment limit | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:10:53 EST |
| bob-plugins | [`bob-plugins@48c26af`](https://github.com/bobs-org/bob-plugins/commit/48c26af1b5347927c5f3d677d0c96852e398f8bf) | feat(ref-reparent): repair refresh and acceptance coverage | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:42:57 EST |
| bob-plugins | [`bob-plugins@d48e1db`](https://github.com/bobs-org/bob-plugins/commit/d48e1db1e29c6de2b4687fe926d6939370671f41) | fix(ref-reparent): repair refresh hook and acceptance checks | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 10:53:04 EST |
| bob-plugins | [`bob-plugins@968ebec`](https://github.com/bobs-org/bob-plugins/commit/968ebec250c0898209de2bebd7c4046b17f79e9b) | test(property-editor): await async stale excursion cleanup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 11:19:14 EST |
| bob-plugins | [`bob-plugins@65f79be`](https://github.com/bobs-org/bob-plugins/commit/65f79beeed01248a24760a30c19d1e0cd78acd05) | fix(ref-reparent): align preview checks and use current Obsidian API | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 12:32:04 EST |
| bob-plugins | [`bob-plugins@01cdd10`](https://github.com/bobs-org/bob-plugins/commit/01cdd10fe4d7da91cac0a86a6c6d49af39e5d29a) | fix(ref-reparent): initialize offer lifecycle and repair acceptance evidence | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 13:50:40 EST |
| bob-plugins | [`bob-plugins@042e068`](https://github.com/bobs-org/bob-plugins/commit/042e06898f10f968a553474eb09d47580519a49e) | fix(refs): refresh open panes after reparent | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 14:30:44 EST |
| bob-plugins | [`bob-plugins@995a53a`](https://github.com/bobs-org/bob-plugins/commit/995a53aa95a2c10dde029d9b3838cc98ea9fe680) | test(acceptance): repair reparent harness setup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:00:40 EST |
| bob-plugins | [`bob-plugins@265ca30`](https://github.com/bobs-org/bob-plugins/commit/265ca30e48071fa17fd2420e86ef25696d2fe651) | test(acceptance): repair reparent harness observations | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:30:45 EST |
| bob-plugins | [`bob-plugins@4a3f84c`](https://github.com/bobs-org/bob-plugins/commit/4a3f84c42cb866994cb4e81dd2453f744c157370) | test(acceptance): place managed ref embed in designated slot | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 15:55:25 EST |
| bob-plugins | [`bob-plugins@9ee6bf6`](https://github.com/bobs-org/bob-plugins/commit/9ee6bf6cb3b5d6b3b3710d24e03dc932bdc17670) | test(acceptance): activate property rows before routing | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:15:02 EST |
| bob-plugins | [`bob-plugins@35988fa`](https://github.com/bobs-org/bob-plugins/commit/35988fa2adec55c98ab988a61ca81d9064ae4d4e) | test(acceptance): choose an eligible residence in picker flow | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:31:05 EST |
| bob-plugins | [`bob-plugins@c2929de`](https://github.com/bobs-org/bob-plugins/commit/c2929de78aa7ea0ab5c3220639683f3b8e1e0820) | test(refs): align reparent acceptance with rename handoff | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 16:53:44 EST |
| bob-plugins | [`bob-plugins@78fd4a0`](https://github.com/bobs-org/bob-plugins/commit/78fd4a065ca9aef3da18fd8b4910623c2813c5f9) | test(refs): correct reparent acceptance assertions | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 17:19:22 EST |
| bob-plugins | [`bob-plugins@468c5b5`](https://github.com/bobs-org/bob-plugins/commit/468c5b5248acca0295e09d18514c05aa7d0e7f3d) | test(refs): isolate YAML acceptance flow lifecycle | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 17:42:54 EST |
| bob-plugins | [`bob-plugins@edaa546`](https://github.com/bobs-org/bob-plugins/commit/edaa54652ce89dab6c1c93a32f0164c4e8ced146) | test(refs): return scalar modal state in acceptance flow | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 18:01:53 EST |
| bob-plugins | [`bob-plugins@09c48c7`](https://github.com/bobs-org/bob-plugins/commit/09c48c7698ba6026970d3268595fde18e923e15e) | fix(refs): refuse reparent with conflicting open panes | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 18:54:38 EST |
| bob-plugins | [`bob-plugins@01a9174`](https://github.com/bobs-org/bob-plugins/commit/01a917470c7107a23800f82fa4a1c0266d6caf28) | test(refs): verify open pane conflicts through picker creation | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 19:17:07 EST |
| bob-plugins | [`bob-plugins@0b59353`](https://github.com/bobs-org/bob-plugins/commit/0b59353662e908dd9dab8dca58b5daebda9dc388) | fix(refs): scope q dismissal to reparent panels | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 19:41:10 EST |
| bob-plugins | [`bob-plugins@4c8c38a`](https://github.com/bobs-org/bob-plugins/commit/4c8c38a50fe038d9dc2531e9843cacf9b6de0f4f) | test(refs): preserve divergent pane acceptance setup | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 20:06:20 EST |
| bob-cli | [`0b6c3ad`](https://github.com/bobs-org/bob-cli/commit/0b6c3ade22e92f9a3b93cb2671d6211b999a26df) | test(refs): retain Athena reference reparent acceptance evidence | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 20:37:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.2][1] | Need parent epic decisions and symbols | 1 |
| read-by | [agent:bob-cli-vg.6.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--1][2] | Need landing findings and dispositions | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--3][2] | Check landing epic requirements and closeout conditions | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--4][2] | Need approved child epic scope and acceptance checklist before finalizing | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--6][2] | Review the active Ref Card epic scope and notes before diagnosing its failed acceptance | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--a][2] | Record final integrated validation, acceptance artifacts, deployment evidence, and completion status | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--c][2] | Need the active epic state and linked plan before recording failed acceptance evidence | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--d][2] | Need the child epic ownership, symbols, notes, and linked plan status for final acceptance closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--e][2] | Review epic acceptance and closeout obligations after the monitored validation failure | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--f][2] | Inspect phase ownership, linked plan, and current evidence while the gate runs. | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--i][2] | Inspect epic status, linked plan, and existing integrated-validation notes before final closure | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--k][2] | Inspect the assigned epic status and linked plan before closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--l][2] | Need assigned epic requirements and existing validation notes before completing closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--m][2] | Review assigned epic progress and referenced completion evidence | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--n][2] | Verify remaining integrated acceptance ownership, plan link, and closeout prerequisites | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--o][2] | Confirm phase scope, status, linked plan, and descendants before closeout | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
