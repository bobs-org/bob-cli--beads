# Bead: bob-cli-vg.6.1 — Reference-side reparent gestures in Obsidian

[Bead Pages](../README.md) / [bob-cli-vg.6](bob-cli-vg.6.md) / bob-cli-vg.6.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) · **Assignee:** `bob-cli-vg.6.1.land`
**Created:** 2026-12-07 03:40:43 EST
**Plan:** [202612/ref\_reparent\_obsidian\_gestures.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_reparent_obsidian_gestures.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_obsidian_gestures.md

<!-- sase:links:end -->

## Description

Complete bob-cli-vg.6 with capability-gated reference reparent gestures, one shared home picker, and safe YAML parent-change offers.

## Notes

[2026-12-07T13:27:42Z · bob-cli-vg.6.1.land] FOLLOW-UP TRIAGE completed before remaining-work proposal using /sase_new_task: reviewed every child note. bob-cli-vg.6.1.1 #1 and .3 #2 are one write-safety defect: added +1 to bob-cli-vh with fresh 6c104d40 focused-run log (84/85 pass, only rename/dead Done 1 !== 0 fails), plus the phases pre-epic 72a70271 reproduction. .1 #2 and .3 #3 are one editor CPU budget issue: added +1 to bob-cli-um with accurately relayed phase measurements (34.89/34.55/35.56 vs 34.5); added DISCOVERED ISSUE corroboration to causally related calibration epic bob-cli-s9.19.7, whose .5 phase is active. .2 #1 scoped ScanContext compile break is already fixed in source by f159d8e1 (both contexts use build_on); recorded that outcome on causal epic bob-cli-vf and DECLINED a duplicate/new task. .2 #2 and .3 #1 real-Obsidian acceptance are explicitly required by this epics Integration section, so DECLINED external follow-ups: retain and implement them in the landing tale. All seven proposal entries have outcomes; no new task created. Searched tasks across statuses, swept recent ci/flake tasks, and inspected active epics with exact causal owners. Final close note must carry these dispositions.

[2026-12-07T13:28:47Z · bob-cli-vg.6.1.land] LAND AUDIT (2026-12-07): Read epic (no prior own notes), every note on .1/.2/.3, linked plan, parent phase bob-cli-vg.6, and all eight governing decisions. Audited bob-plugins commits 2138f159, 630aa882, 6c104d40 and actual 174c/d/e/f/g, 298v/w/m, 242e, 249v, 641b/640/682 implementations; audited primary 1ee82527 and glossary:ref-card. Service argv/online contract, candidate ranking, report adapter, capability gating, ordinary-task dispatch, and authorized glossary correction are present. However reported safety completeness is false: (A) refYamlOfferSeq has no production initialization; deleting the test fixtures artificial initialization makes first Done return stale-excursion with no modal. (B) queuePutBack runs while session.committing; deferred-apply probe restores and settles put-back before apply finishes, masking its result. YAML apply checks only file existence and still invokes the command after parent bytes change; it does not save affected task/destination buffers. propertyEditorYamlDoneAttempt ignores offered.ok and clears recovery state after conflicts. (C) picker SaveViews saves two divergent same-path buffers and returns ok; preview RelatedPaths reads report.repaired_files at the wrong level and leaves live task route endpoints without .md, missing affected files. Close during a deferred applied move yields one apply and zero refreshes. Revalidation precedes, rather than follows, awaited saves. (D) missing ledger API lets exact ref notes reach generic parent writer (probe genericOpened=1); managed-embed lookup checks only target Markdown file existence, accepts arbitrary-non-task block IDs. Modal key handlers are DOM-only rather than Obsidian scope routes; acceptance must verify all Esc aliases with focus outside the panel. These are epic-owned corrections, not follow-up tasks. Focused command after npm ci: node --test --require ./scripts/hermetic-bob-env.cjs scripts/test-ledger-tools-ref-reparent.cjs scripts/test-ledger-tools-ref-reparent-picker.cjs scripts/test-ledger-tools-ref-yaml-reparent-offer.cjs scripts/test-navigation-hotkeys-ref-reparent-dispatch.cjs scripts/test-ledger-tools-property-editor-write-safety.cjs -> 84/85, sole known bob-cli-vh failure. The passing tests mask these guards via stubbed initialization/results and do not supply the required real-Obsidian flow. No new just check or full plugin suite claimed. Remaining medium tale must repair these seams, add/run original integration acceptance, verify and deploy, then close this epic and only parent phase bob-cli-vg.6 in its own turn.

[2026-12-07T13:28:54Z · bob-cli-vg.6.1.land] POST-START INTEGRATION: inspected history since plan creation 2026-12-07T08:40:43Z (broader than first child commit) and fetched both origins. bob-cli at 1ee82527, plugins at 6c104d40; no newer origin commits, PR or branch merge pending. Non-epic bob-cli e2753506 scoped scan preserves parent_reverts beside scope; 95e69689 makes candidates read-only/lazy per ScanContext without changing capture-targets or reparent report; f159d8e1 fixes the two scoped constructors. Plugin drift 2e957a1d only fixes Gaps ghost-row fixture request keys/docs and does not need reparent routing. No separate integration edit needed for that drift; the guard failures in the preceding note remain epic work. Both sase bead epic-symbols bob-cli-vg.6.1 and bob-cli-vg.6 are empty; just --summary has no symvision recipe. Do not close or mark the epic plan done until the remaining tale passes its acceptance and closeout.

[2026-12-07T14:23:25Z · 1l4--code] Restyled Ctrl+Shift+- Change reference home picker (kind_groups=badges) in bob-plugins on top of 0fd09b57: 174e paint helpers (hue pip, basename, under-X meta, Area/Project/Inbox badge, current/sub-project chips, scroll-into-view), 298aa data-kind on the kind span only, ledger-tools styles for the bounded modal/rows/status/footer and parent-stage inline-flex gap, docs/bob-navigation-hotkeys.md, unit coverage in test-ledger-tools-ref-reparent-picker.cjs, and real-Obsidian look e2e scripts/obsidian-ref-reparent-picker-look-e2e.cjs. Look GO via TMPDIR=/tmp BOB_BIN=$cargo-target/debug/bob BOB_CLI_DIR=<bob-cli checkout> xvfb-run -a node --experimental-websocket scripts/obsidian-ref-reparent-picker-look-e2e.cjs -o /tmp/ref-reparent-picker-look (light/dark/scrolled PNGs). Deployed with bob plugins sync --no-pull -p bob-ledger-tools from this dirty descendant of 0fd09b57; host commit of the restyle follows. No headed groups. Did not close or change status of any bob-cli-vg* bead.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md) | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e1cd8c2`](https://github.com/bobs-org/bob-plugins/commit/e1cd8c297ae61a2f693f70ff4e687692804f8a53) | feat(ref): finish safe reparent gesture guards and acceptance harness | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 2026-12-07 09:31:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vg.6.1.2][1] | Need parent epic decisions and symbols | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md

<!-- sase:referenced-by:end -->
