# Bead: bob-cli-qq — Property Card Cabinets

[Bead Pages](../README.md) / bob-cli-qq

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.6m.linker.w0` · **Assignee:** `bob-cli-qq.land`
**Created:** 2026-11-26 16:09:02 EST
**Plan:** [202611/property\_card\_cabinets.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/property_card_cabinets.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/property_card_cabinets.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-r5][2] | Cabinets go-live (bob-cli-qq.9) still edits kit hunks near 240m/240q; land this after qq closes to avoid colliding |
| related | [bead:bob-cli-rq][3] | Cabinets epic that owns the cabinets-chrome suite; its land run will hit this failing test |
| related | file:explicit:415c27411b93bc22877d0ac9 | attached via sase artifact create --bead |
| related | file:explicit:ba9d720edea669b9c2079a0e | attached via sase artifact create --bead |
| related | file:explicit:e9a1f8d6435f5e75760635ef | attached via sase artifact create --bead |

_Plus 21 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/property_card_cabinets.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-r5/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-rq/README.md

<!-- sase:links:end -->

## Description

Child areas, sub-projects, notebooks, albums, and album records open as collapsible cabinets at the bottom of their note's Property Card. Each cabinet shows exactly the data its H2 section showed. Album Schema and bank Setup move into the same chrome as a restyled Properties cabinet, and `_` becomes a numbered, cancel-safe cabinet pick. The stored catalogs stay bob-owned Markdown, and nothing in bob-cli, the release train, or Bob Mac Capture changes. The work lands dark beside bob-cli-qj, bob-cli-qm, and bob-cli-qp and switches on only after the sibling go-lives it would race.

## Notes

[2026-11-27T12:29:31Z · bob-cli-qm.land] DISCOVERED ISSUE (from the bob-cli-qm landing; proposed by bob-cli-qm.7--1 note #6): bob-cli-qm.7 (bob-plugins eca733c2) deleted the Notebook/Prose preview gate and its cardPreviewKinds key. The cabinets runner still seeds the dead key: bob-plugins scripts/obsidian-cabinets-e2e.cjs:20 GATE_DATA has cardPreviewKinds: ["notebook", "prose"], line 490 gateClosed has cardPreviewKinds: [], and the wrapper scripts/test-obsidian-cabinets-e2e.cjs:73 pins that seed with assert.match. ledger-tools ignores the key, so nothing breaks. Drop it from both objects and the wrapper assertion when bob-cli-qq.9 removes cabinetsPreview. Keep scripts/test-ledger-tools-cabinets-kit.cjs:102: it deliberately passes cardPreviewKinds as a foreign key to prove it never enables cabinets.

[2026-11-27T13:16:39Z · bob-cli-qp.land] DISCOVERED ISSUE (from the bob-cli-qp landing; proposed by bob-cli-qp.7 note #3 plus lander integration review): (1) The cabinets runner counts only uncaught exceptions. bob-plugins scripts/obsidian-cabinets-e2e.cjs:700 records Runtime.exceptionThrown and gates no-runtime-exceptions at :1483, but it never subscribes to Runtime.consoleAPICalled. CodeMirror reports extension and keymap failures through console.error, which is how the 240wg atomicRanges TypeError ('.between is not a function', introduced by a4bd99f2) hit every Live Preview Vim/arrow motion in the deployed vault without ever failing a cabinets run. bob-cli-qp.7 repaired the facet (propertyCardCabinetAbsorbAtomicRangeSet, unit-covered in scripts/test-ledger-tools-cabinets-absorption.cjs since 2bd92b19). Mirror the Ref Card runner (scripts/obsidian-ref-card-acceptance-e2e.cjs:523 consoleErrors plus flows.cjs:602) so console.error during cursor motions fails acceptance. (2) bob-cli-qp.8 (4410a5bf) deleted the Ref Card gate, so refCardPreview is a dead key like cardPreviewKinds (note #1). The runner still seeds it at obsidian-cabinets-e2e.cjs:20 (GATE_DATA refCardPreview: true) and :780 (gateClosed refCardPreview: false), and scripts/test-obsidian-cabinets-e2e.cjs:77 pins it with assert.match. ledger-tools ignores it, so nothing breaks. Drop it together with cardPreviewKinds when bob-cli-qq.9 removes cabinetsPreview, and keep scripts/test-ledger-tools-cabinets-kit.cjs:102 as the foreign-key negative test. Left to qq because qq.8 and qq.9 own and are actively changing these files.

[2026-11-27T23:18:24Z · bob-cli-qq.10.land] RESOLVED (bob-cli-qq.10 landing): note #1 and note #2 part 2 (dead cardPreviewKinds/refCardPreview runner keys): switch-on 64268af9 dropped them from the cabinets runner (no GATE_DATA/gateClosed remain), and scripts/test-obsidian-cabinets-e2e.cjs:83 now asserts they are retired. scripts/test-ledger-tools-cabinets-kit.cjs:100-106 keeps the stale-key negative test (cabinetsPreview/cardPreviewKinds/refCardPreview neither disable cabinets nor throw). Note #2 part 1 (console.error never counted): polish b6ae31d8 subscribes Runtime.consoleAPICalled (obsidian-cabinets-e2e.cjs:743), adds the mandatory no-console-errors check (:1603), and wraps Live Preview Vim/arrow motions in cursor-motions-no-console-errors (:1423). GO runs go-3/go-4 and switch-on smoke run-3 each recorded 0 console errors.

[2026-11-27T23:22:26Z · bob-cli-qq.10.land] LANDING BLOCKER (bob-cli-qq.10.land, after closing child epic bob-cli-qq.10). bob-cli-qq stays OPEN and plan:202611/property_card_cabinets.md stays unfinished.

RECHECKED AND OK: phases qq.1-qq.9 and child epic qq.10 are closed, and every "Epic acceptance (land agent)" bullet holds on bob-plugins master f35848b4. cabinetsPreview and all gate branches are gone. bob plugins sync -d shows 34 unchanged. GO is on qq.8 (file:explicit:36ae0363a0a42f0422dbe45c) and the smoke evidence on qq.9/qq.10.5 (file:explicit:b43b18736a494f39c0fdc3fc). 191/191 focused and passive suites pass, with zero writes/spawns. build:check and docs:check pass. No bob-cli code changed. epic-symbols for bob-cli-qq: none. Notes #1/#2 are resolved (note #3). qq.7 #3 (stray console.log) was removed by 64268af9.

BLOCKER: the plan's own Design "Reveal and navigation" contract (line 499) and the acceptance matrix Absorption row (line 964) are not fully met or proven:
1. `#Records` heading navigation never opens the Records cabinet. cabinetRecordsReveal (241tb:656) exists, but its only caller path, the document click handler propertyCardCabinetHostRevealNavigation (241al:540-580), resolves kinds from PROPERTY_CARD_HOST_CATALOG_HEADINGS (areas/projects/notebooks/albums) only. A `[[album#Records]]` link or an Outline-pane "Records" click on a closed Records cabinet falls through to native navigation onto the hidden H2.
2. Outline-pane reveal is implemented for host kinds (241al:543,552) but has no unit test and no live runner check.
3. Find's strict-inside reveal is unit-tested (test-ledger-tools-cabinets-absorption) but has no live runner check. The qq.3 note #2 PROPOSED FOLLOW-UP deferred live confirmation of heading-nav and Find reveal to qq.8. qq.8's GO runs only cover `[[cash#Projects]]` (fail-open-heading-navigation-reveals-cabinet), and the 10.4 review file:explicit:5bf65e106cb27f85a4297967 does not mention Find or the Outline pane.

TO CLOSE: wire records into the heading-navigation reveal (link and Outline pane) and add unit cases for `#Records` and Outline-pane reveal. Add runner checks to scripts/obsidian-cabinets-e2e.cjs for Find strict-inside reveal, Outline-pane reveal, and `#Records` reveal. Bump/build/test/sync per bob-plugins AGENTS.md, run the runner once on athena, and retain the evidence. Then close bob-cli-qq and mark plan:202611/property_card_cabinets.md done. Related lander task bob-cli-rp (Ctrl+J/K onto absorbed H2s) is the same class of navigation gap, but it is separate work.

[2026-11-28T01:24:39Z · g7.f1--3] LANDING BLOCKER (g7.f1 GO-2, allowed in-scope rerun). bob-cli-qq stays OPEN and plan:202611/property_card_cabinets.md stays wip. No third product GO.

GO-2 monitor 1t3wdd3ph0rr on athena (xvfb-run, scratch vault /tmp/bob-cabinets-e2e-JtKlcK, Obsidian 1.15.1). Tree: 0a1b1170 overlay of bob-ledger-tools 1.174.2 (committed 2333aa72b55d70c53e6b152a1fc9f84e0a933096 `fix(ledger-tools): reveal cabinets from Outline, Find, and Records links`). Verdict NO-GO. assertionCounts pass 103 fail 3. 0 console errors, 0 runtime exceptions, 0 passive writes/spawns, scratch markdown unchanged. 70/70 screenshots captured. Album paint median 98 ms / Projects 88 ms, no long tasks.

Mandatory failures (same three as GO-1; the two GO-1 fail-open album-records checks now pass):
1. find-strict-inside-reveals-stored-source — Find opened on `Project catalog sentinel` (1/1) but strictlyInside=false, rawVisible=false, cursor at 37 outside range 112–188. Shot: Albums expanded, Projects cabinet not revealed.
2. outline-pane-reveals-cabinet — Outline items were Cash headings even on eat.md Records probes. Clicking Projects did not expand (head.found=false). Records click=null. Shot: eat.md native Records callout with Cash outline, Notes selected.
3. records-link-reveals-cabinet — recordsTarget=null, recordsClick=null after resetPanels. Records cabinet collapsed in viewport. Probe still shows the native Records callout visible/not absorbed. Jump to Records lives under ## Notes in the album matrix shots and was not found in the Reading preview root for this check.

This is product, not infra (no xvfb/CDP/undici/SSH failure). fail-open-heading-navigation-reveals-cabinet still passes for [[cash#Projects]]. 1.174.2 recovered the two album fail-open hides and moved Jump to Records under ## Notes; live Find/Outline/#Records reveal still do not open the cabinet.

Evidence:
- report file:explicit:415c27411b93bc22877d0ac9
- review file:explicit:e9a1f8d6435f5e75760635ef (every PNG verdicted; 3 fail, 67 matrix pass)
- shots tar file:explicit:ba9d720edea669b9c2079a0e
- monitor file:monitor-diagnostic-manifest:1t3wdd3ph0rr file:monitor-retained-log:1t3wdd3ph0rr
- local copy /tmp/cabinets-e2e-11742/; GO-1 remains /tmp/cabinets-e2e-0a1b1170/

origin/master is now 145b4a3d (ra.6 stale-rail evidence after 2333aa72). Next landing: take upstream, fix Find/Outline/Records reveal in 240wg/241al/241tb or the runner, one new athena scratch-vault GO, then retain/sync/close. Do not refile bob-cli-ri through rp. Do not fix bob-cli-q5. qq.4 remains unresolved. Did not run bob plugins sync. Did not close bob-cli-qq. Parent-plan follow-up ideas were not filed.

[2026-11-28T15:54:16Z · research.6r.cld] DISCOVERED ISSUE: The Projects cabinet header counts closed projects as nested (cause: qq.6 host catalog providers, bob-plugins a4bd99f2). propertyCardCabinetHostSourceCounts (plugins/bob-ledger-tools/src/241al-plugin-cabinet-host-catalogs.js:38) counts every indented [[...]] bullet as nested, so the children of a Projects callout's '- **Closed**' group become 'nested'. propertyCardCabinetHostApply (241al:177) prefers these stored counts, giving a summary of '${total} projects · ${nested} nested'. Reproduced by running the function on live vault callouts on 2026-11-28: bob.md parses {direct:4,nested:4}, header '8 projects · 4 nested' when it should be '4 open · 4 closed'; sase.md parses {23,38}, header '61 projects · 38 nested'; sase_clean.md parses {0,1}, header '1 project · 1 nested'. Impact: a misleading header on 23 project/area hosts. It also blocks cardinality-based cabinet defaults, which need the open-project count (research:202611/cabinet_cardinality_defaults__cld.md §3.2, R2). Fix: treat bullets under '- **Closed**' as closed and lead the Projects summary with the open count.

[2026-11-28T16:12:58Z · research.6r.final] DISCOVERED ISSUE: (research.6r lead, verified in bob-plugins master source) Two defects in the cabinet kit this epic created. (1) The semantic toggle router cannot toggle Outline: 240we-plugin-cabinet-toggle.js gates the delegated-fold branch on spec.role === 'config' (line 15), but outline is role 'content' with no regi

… and 2715 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-qq.1](bob-cli-qq.1.md) | Cabinet gate, model, session state, provider registry, and the view collector | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.2](bob-cli-qq.2.md) | Walker-footer overlay push/pop API | ✓ closed | small | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.3](bob-cli-qq.3.md) | Catalog recognition, ownership claims, render-time hiding, and the body renderer | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.4](bob-cli-qq.4.md) | One cabinet chrome, delegation, the stack, and the CSS region | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.5](bob-cli-qq.5.md) | The \`\_\` dispatch and numbered cabinet pick | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.6](bob-cli-qq.6.md) | Areas, Projects, Notebooks, and Albums cabinets on area and project cards | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.7](bob-cli-qq.7.md) | The album Records cabinet | ✓ closed | medium | 2026-11-26 | 1 | 1 |
| [bob-cli-qq.8](bob-cli-qq.8.md) | Real-Obsidian acceptance and screenshot review with the gate open | ✓ closed | medium | 2026-11-26 | 1 | 8 |
| [bob-cli-qq.9](bob-cli-qq.9.md) | Switch cabinets on, docs, approved memory, and clean deploy | ✓ closed | medium | 2026-11-26 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-qq: Property Card Cabinets [in_progress]"]
    n1["bob-cli-qq.1: Cabinet gate, model, session state, provider registry, and the view collector [closed]"]
    n2["bob-cli-qq.10: Finish Property Card Cabinets — acceptance GO, go-live, and close bob-cli-qq [closed]"]
    n3["bob-cli-qq.10.1: Bring the Reading cabinet paint within the 2x inline budget [closed]"]
    n4["bob-cli-qq.10.2: Fix the intermittent Reading card miss in the shared property-card host [closed]"]
    n5["bob-cli-qq.10.3: Footer overlay narrow clipping, Areas title row, and runner console errors [closed]"]
    n6["bob-cli-qq.10.4: Rerun real-Obsidian Cabinets acceptance to GO and close bob-cli-qq.8 [closed]"]
    n7["bob-cli-qq.10.5: Delete the cabinets gate, convert the tests, deploy, and smoke [closed]"]
    n8["bob-cli-qq.10.6: Cabinets docs in both repos, approved memory, and close bob-cli-qq.9 [closed]"]
    n9["bob-cli-qq.2: Walker-footer overlay push/pop API [closed]"]
    n10["bob-cli-qq.3: Catalog recognition, ownership claims, render-time hiding, and the body renderer [closed]"]
    n11["bob-cli-qq.4: One cabinet chrome, delegation, the stack, and the CSS region [closed]"]
    n12["bob-cli-qq.5: The `_` dispatch and numbered cabinet pick [closed]"]
    n13["bob-cli-qq.6: Areas, Projects, Notebooks, and Albums cabinets on area and project cards [closed]"]
    n14["bob-cli-qq.7: The album Records cabinet [closed]"]
    n15["bob-cli-qq.8: Real-Obsidian acceptance and screenshot review with the gate open [closed]"]
    n16["bob-cli-qq.9: Switch cabinets on, docs, approved memory, and clean deploy [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n2 --> n4
    n2 --> n5
    n2 --> n6
    n2 --> n7
    n2 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n1 -.-> n11
    n3 -.-> n6
    n4 -.-> n6
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n8
    n9 -.-> n12
    n10 -.-> n13
    n10 -.-> n14
    n11 -.-> n12
    n11 -.-> n13
    n11 -.-> n14
    n12 -.-> n15
    n13 -.-> n15
    n14 -.-> n15
    n15 -.-> n16
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-qq.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-qq.1.md) | [bob-cli-qq.1](bob-cli-qq.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.10.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.1/README.md) | [bob-cli-qq.10.1](bob-cli-qq.10.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-qq.10.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.2/README.md) | [bob-cli-qq.10.2](bob-cli-qq.10.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.10.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-qq.10.3.md) | [bob-cli-qq.10.3](bob-cli-qq.10.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.10.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.4/README.md) | [bob-cli-qq.10.4](bob-cli-qq.10.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.10.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.5/README.md) | [bob-cli-qq.10.5](bob-cli-qq.10.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.10.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.6/README.md) | [bob-cli-qq.10.6](bob-cli-qq.10.6.md) | 2 |
| [bbugyi200.apollo.bob-cli-qq.10.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.10.land/README.md) | [bob-cli-qq.10](bob-cli-qq.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.2/README.md) | [bob-cli-qq.2](bob-cli-qq.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.3/README.md) | [bob-cli-qq.3](bob-cli-qq.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-qq.4.md) | [bob-cli-qq.4](bob-cli-qq.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.5/README.md) | [bob-cli-qq.5](bob-cli-qq.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.6/README.md) | [bob-cli-qq.6](bob-cli-qq.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.7/README.md) | [bob-cli-qq.7](bob-cli-qq.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-qq.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-qq.8/README.md) | [bob-cli-qq.8](bob-cli-qq.8.md) | 8 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@c0a5c4d`](https://github.com/bobs-org/bob-plugins/commit/c0a5c4dd4dfa21eebf778834c464ae8e58b9a47f) | feat(ledger): add walker-footer overlay API | [bob-cli-qq.2](bob-cli-qq.2.md) | 2026-11-26 16:21:24 EST |
| bob-plugins | [`bob-plugins@1e29d7c`](https://github.com/bobs-org/bob-plugins/commit/1e29d7ce681c5e83db4cccdd028d292153957815) | feat(cabinets): add catalog absorption kit (bob-cli-qq.3) | [bob-cli-qq.3](bob-cli-qq.3.md) | 2026-11-26 16:40:14 EST |
| bob-plugins | [`bob-plugins@9c1123b`](https://github.com/bobs-org/bob-plugins/commit/9c1123bdf6c224d1e5cefa54ad5e5135070a907e) | feat(cabinets): add gated cabinet kit and view state | [bob-cli-qq.1](bob-cli-qq.1.md) | 2026-11-26 17:08:09 EST |
| bob-plugins | [`bob-plugins@9527ee1`](https://github.com/bobs-org/bob-plugins/commit/9527ee14e2fa4193bdd3fbc9d85017094f39ef90) | feat(ledger-tools): add cabinet plugin features and refresh docs inventory | [bob-cli-qq.4](bob-cli-qq.4.md) | 2026-11-26 20:42:29 EST |
| bob-plugins | [`bob-plugins@5e2c0bd`](https://github.com/bobs-org/bob-plugins/commit/5e2c0bd54aaeb8c6fe4012f36277f0ace0fb0bde) | feat(cabinets): add numbered cabinet pick and \_ dispatch | [bob-cli-qq.5](bob-cli-qq.5.md) | 2026-11-26 20:54:14 EST |
| bob-plugins | [`bob-plugins@6cb79d7`](https://github.com/bobs-org/bob-plugins/commit/6cb79d73bc0602ea6d5f8902783c16b7e1683912) | feat(cabinets): add the album Records cabinet | [bob-cli-qq.7](bob-cli-qq.7.md) | 2026-11-26 21:05:14 EST |
| bob-plugins | [`bob-plugins@a4bd99f`](https://github.com/bobs-org/bob-plugins/commit/a4bd99f27b1980539e7ebedf87e39c4897670f26) | feat(cabinets): add host catalog providers | [bob-cli-qq.6](bob-cli-qq.6.md) | 2026-11-26 21:46:47 EST |
| bob-plugins | [`bob-plugins@7e0ba56`](https://github.com/bobs-org/bob-plugins/commit/7e0ba5695e86ea88c4f103e682c38e342f43a701) | test(cabinets): add real Obsidian acceptance runner | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-26 22:14:41 EST |
| bob-plugins | [`bob-plugins@18e6cb9`](https://github.com/bobs-org/bob-plugins/commit/18e6cb9980eb028d04f8841fea9f0cd2ac85d207) | test(cabinets): retain failed real-Obsidian acceptance evidence | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-26 22:48:25 EST |
| bob-plugins | [`bob-plugins@bd1af86`](https://github.com/bobs-org/bob-plugins/commit/bd1af8607014226cc86b75845c5739032295643a) | fix(cabinets): add report fixtures and record properties stack | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-26 23:24:11 EST |
| bob-plugins | [`bob-plugins@66667b1`](https://github.com/bobs-org/bob-plugins/commit/66667b1c224fd2403f0ac7ceb9d46850d091441e) | test(cabinets): preserve attempt 4 report and attempt 5 launcher | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-26 23:38:01 EST |
| bob-plugins | [`bob-plugins@f279186`](https://github.com/bobs-org/bob-plugins/commit/f279186d37b5cad0054cec52bfb1e9b85d0e5f4e) | fix(cabinets): preserve Obsidian startup diagnostics | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-26 23:50:30 EST |
| bob-plugins | [`bob-plugins@e9f0c07`](https://github.com/bobs-org/bob-plugins/commit/e9f0c0703a8b10576663374883e2bb4b0ad277c2) | fix(cabinets-e2e): isolate Xvfb temporary storage | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-27 00:16:24 EST |
| bob-plugins | [`bob-plugins@c476086`](https://github.com/bobs-org/bob-plugins/commit/c476086a9a7135ad944993ed9ea0d715ec3fcddd) | fix(cabinets): repair acceptance fixtures and narrow bank layout | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-27 00:57:29 EST |
| bob-plugins | [`bob-plugins@28e7573`](https://github.com/bobs-org/bob-plugins/commit/28e7573951895c58e1917815d96e08c646b873ae) | fix(cabinets): absorb every Live Preview catalog and keep cabinet bodies painted | [bob-cli-qq.8](bob-cli-qq.8.md) | 2026-11-27 08:08:11 EST |
| bob-plugins | [`bob-plugins@b6ae31d`](https://github.com/bobs-org/bob-plugins/commit/b6ae31d8f5b89bc7898cefc79a0f21000c25dd87) | fix(cabinets): polish footer overlay and acceptance checks | [bob-cli-qq.10.3](bob-cli-qq.10.3.md) | 2026-11-27 09:28:42 EST |
| bob-plugins | [`bob-plugins@1c4266e`](https://github.com/bobs-org/bob-plugins/commit/1c4266ed9bf938e83719e47f93175e1d0a3e1eae) | fix(ledger-tools): recover Reading property cards after plugin reload | [bob-cli-qq.10.2](bob-cli-qq.10.2.md) | 2026-11-27 10:27:41 EST |
| bob-plugins | [`bob-plugins@17a64fa`](https://github.com/bobs-org/bob-plugins/commit/17a64fabb6040db49d8fd77bec404d4f513913d7) | perf(ledger-tools): defer gate-open Reading inline paint for projects/records cabinets | [bob-cli-qq.10.1](bob-cli-qq.10.1.md) | 2026-11-27 10:53:10 EST |
| bob-plugins | [`bob-plugins@cb31472`](https://github.com/bobs-org/bob-plugins/commit/cb314726d4b5badf36aa1afcc6ec75303a47fb05) | perf(ledger-tools): keep gate-open Reading cabinet paint within 2x inline | [bob-cli-qq.10.1](bob-cli-qq.10.1.md) | 2026-11-27 14:06:40 EST |
| bob-plugins | [`bob-plugins@3c3333b`](https://github.com/bobs-org/bob-plugins/commit/3c3333b00043b7f6fb0d49064abe5b1061707d7b) | fix(cabinets): bring real-Obsidian acceptance to GO | [bob-cli-qq.10.4](bob-cli-qq.10.4.md) | 2026-11-27 15:47:38 EST |
| bob-plugins | [`bob-plugins@64268af`](https://github.com/bobs-org/bob-plugins/commit/64268af9b91195b065e69cedbfc67733d91b4222) | feat(cabinets)!: switch property-card cabinets on and delete the preview gate | [bob-cli-qq.10.5](bob-cli-qq.10.5.md) | 2026-11-27 17:17:44 EST |
| bob-cli | [`31fe163`](https://github.com/bobs-org/bob-cli/commit/31fe16372e608ae8813edee41b21a9dfdc266c96) | docs(memory): cabinets glossary, card strands, and absorb-at-render-time decision | [bob-cli-qq.10.6](bob-cli-qq.10.6.md) | 2026-11-27 17:45:53 EST |
| bob-plugins | [`bob-plugins@f35848b`](https://github.com/bobs-org/bob-plugins/commit/f35848b4c1609395af69b15fad1762c3e0e3c25b) | docs(cabinets): add cabinets reference and update the family pages | [bob-cli-qq.10.6](bob-cli-qq.10.6.md) | 2026-11-27 17:47:04 EST |
| bob-cli--plans | [`bob-cli--plans@9c7a669`](https://github.com/bobs-org/bob-cli--plans/commit/9c7a669a0b77cccca9f24aff033afa8aa4af4b34) | chore(plans): mark finish\_property\_card\_cabinets done after bob-cli-qq.10 landing | [bob-cli-qq.10](bob-cli-qq.10.md) | 2026-11-27 18:23:33 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1hp--code][1] | Check whether the cabinets-chrome album Schema fold failure belongs on the Property Card Cabinets epic | 1 |
| read-by | [agent:bob-cli-qp.land][2] | Check whether cabinets already knows about the atomicRanges console-error gap and stale ref gate keys in its runner | 2 |
| read-by | [agent:bob-cli-qq.10.2][3] | Need parent plan path and design contract for reading-miss | 1 |
| read-by | [agent:bob-cli-qq.10.6][4] | need parent plan path for memory drafts | 1 |
| read-by | [agent:bob-cli-qq.10.land][5] | Need the parent link and its notes for landing | 1 |
| read-by | [agent:bob-cli-qq.5][6] | Need epic scope for phase qq.5 | 1 |
| read-by | [agent:bob-cli-qq.7][7] | need epic scope and sibling repo info | 2 |
| read-by | [agent:bob-cli-qq.8--3][8] | Confirm the parent bead scope and preserve its status as requested | 1 |
| read-by | [agent:bob-cli-ra.land][9] | Check whether the album Schema cabinets-chrome failure is causally linked to the cabinets epic | 2 |
| read-by | [agent:bob-cli-rz.4][10] | Check whether the pre-existing Records/Outline/Find cabinet e2e failures are tracked | 2 |
| read-by | [agent:bob-cli-rz.land][11] | Check whether the cabinets epic causally owns the navigation regression | 1 |
| read-by | [agent:bob-cli-s9.15.1.8.1.5.land][12] | Check whether card recovery and drawer failures belong to active cabinet epic | 1 |
| read-by | [agent:bob-cli-sa.land][13] | Check whether the in-progress Property Card Cabinets epic has open phases that still assume the old _ key grammar replaced by bob-cli-sa | 1 |
| read-by | [agent:g7.f1--code][14] | Need epic status, notes, and parent landing blocker before implementing close | 2 |
| read-by | [agent:research.6o.cdx][15] | Inspect the active epic for independent link-walk research | 1 |
| read-by | [agent:research.6o.cld][16] | Need to know the in-progress epic to plan parallel link-walk work | 1 |
| read-by | [agent:research.6o.gem][17] | Understand bob-cli-qq epic scope and phases for parallel planning | 1 |
| read-by | [agent:research.6o.grk][18] | Need the in-progress cabinets epic scope for parallel-work coordination | 1 |
| read-by | [agent:research.6o.mus][19] | Research link-walk extension: understand in-progress cabinets epic scope for parallel-work assessment | 1 |
| read-by | [agent:research.6r.cld][20] | Check whether the Projects cabinet summary mislabel belongs to the cabinets epic | 1 |
| read-by | [agent:research.6r.final][21] | Check whether the cabinets epic causally owns the newly verified cabinet bugs | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hp.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qp.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.2/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.6/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.10.land/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.5/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-qq.7/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-qq.8.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ra.land/README.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.4.md
[11]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.land.md
[12]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-s9.15.1.8.1.5.land/README.md
[13]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-sa.land/README.md
[14]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.g7.f1.md
[15]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.cdx/README.md
[16]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.cld/README.md
[17]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.gem/README.md
[18]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.grk/README.md
[19]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6o.mus/README.md
[20]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.cld/README.md
[21]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6r.final/README.md

<!-- sase:referenced-by:end -->
