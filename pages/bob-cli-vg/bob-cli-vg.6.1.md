# Bead: bob-cli-vg.6.1 — Reference-side reparent gestures in Obsidian

[Bead Pages](../README.md) / [bob-cli-vg.6](bob-cli-vg.6.md) / bob-cli-vg.6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-vg.6` · **Assignee:** `bob-cli-vg.6.1.land`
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

_Plus 18 automatic references — see [Referenced By](#referenced-by)._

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
| [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md) | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`0b6c3ad`](https://github.com/bobs-org/bob-cli/commit/0b6c3ade22e92f9a3b93cb2671d6211b999a26df) | test(refs): retain Athena reference reparent acceptance evidence | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 20:37:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.2][1] | Need parent epic decisions and symbols | 1 |
| read-by | [agent:bob-cli-vg.6.1.land][2] | Need the epic scope, children, and linked plan file | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--1][3] | Need landing findings and dispositions | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--3][3] | Check landing epic requirements and closeout conditions | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--4][3] | Need approved child epic scope and acceptance checklist before finalizing | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--6][3] | Review the active Ref Card epic scope and notes before diagnosing its failed acceptance | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--a][3] | Record final integrated validation, acceptance artifacts, deployment evidence, and completion status | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--c][3] | Need the active epic state and linked plan before recording failed acceptance evidence | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--d][3] | Need the child epic ownership, symbols, notes, and linked plan status for final acceptance closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--e][3] | Review epic acceptance and closeout obligations after the monitored validation failure | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--f][3] | Inspect phase ownership, linked plan, and current evidence while the gate runs. | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--i][3] | Inspect epic status, linked plan, and existing integrated-validation notes before final closure | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--k][3] | Inspect the assigned epic status and linked plan before closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--l][3] | Need assigned epic requirements and existing validation notes before completing closeout | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--m][3] | Review assigned epic progress and referenced completion evidence | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--n][3] | Verify remaining integrated acceptance ownership, plan link, and closeout prerequisites | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--o][3] | Confirm phase scope, status, linked plan, and descendants before closeout | 2 |
| read-by | [agent:bob-cli-vg.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.6.1.2/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.6.1.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-vg.6.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vg.land/README.md

<!-- sase:referenced-by:end -->
