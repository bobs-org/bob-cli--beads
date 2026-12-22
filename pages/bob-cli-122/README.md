# Bead: bob-cli-122 — Send Bob agent tasks to a chosen machine

[Bead Pages](../README.md) / bob-cli-122

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.land`
**Created:** 2026-12-21 16:10:17 EST · **Closed:** 2026-12-22 13:36:13 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_machine_routing.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:bob-cli-135][2] | Proposed by phase bob-cli-122.10 (notes 3 and 5) while building the MACHINE menu |
| related | [bead:bob-cli-136][3] | Proposed by phase bob-cli-122.11: the MACHINE menu it tests shipped with this epic |
| related | [bead:bob-cli-137][4] | Proposed by phases bob-cli-122.11 and .9: apollo runs agents since this epic, but its gates reach no phone |
| related | [bead:bob-cli-138][5] | Proposed by phase bob-cli-122.11: builds on the per-task machine this epic added |
| related | [bead:bob-cli-139][6] | Found by phase bob-cli-122.11 while checking apollo's Agent Cards; predates the epic |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-135/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-136/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-137/README.md
[5]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-138/README.md
[6]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-139/README.md

<!-- sase:links:end -->

## Description

Bryan can address a Bob `#agent` task to athena or apollo while capturing it, exactly that machine claims and runs it, and every surface shows where it will run.

## Notes

[2026-12-22T01:24:30Z · 1pl--code] bob-cli-123 landed in sase-bob as a517c05: the daily cap and the review hold are gone, so this epic's daily_caps = each decision no longer applies. Tests that count one budget debit per request still hold, because the budget table stays as a plain daily count. For 122.3's rebase: Ledger.reserve and reserve_redo no longer take daily_cap, BudgetExhaustedError is removed, LaunchDesk.recheck has no caps argument, UNREVIEWED_STATES moved from intake.py to tick.py, and dispatch status JSON is schema_version 2. Core's limits are lifted in the shared chezmoi sase.yml (eb8dc99a), so apollo gets that too. athena already runs a517c05.

[2026-12-22T01:37:22Z · bob-cli-124--review] DISCOVERED ISSUE: While reviewing current bead bob-cli-124 at e94d406e, I found that docs/capture.md:9211 still says capture-parse and capture-complete report revision 53. Phase bob-cli-122.5 (ebf4c6ef) raised GRAMMAR_REVISION to 54 in src/native/capture_language/mod.rs. Both commands use that constant, and docs/reference/compatibility.md and docs/reference/json-capture.md already say 54. Please align the current-version sentence while retaining the historical explanation of 53.

[2026-12-22T04:18:42Z · bob-cli-121.land] DISCOVERED ISSUE: bob-cli-121.1 #4 and bob-cli-121.2 #4 reproduced at bob-cli 59e2e9850 + bob-plugins 58aabc22. just docs-check fails at 6029/6000 on docs/reference/plugins/bob-ledger-tools.md. bob_docs.markdown.count_words gives 5993 at f2efd950 and 6029 from d838d338 (122.4), unchanged through ab73836a (122.9). Please keep the machine guidance and return the reference below cap during landing. Corroborated broader headroom task bob-cli-zb.

[2026-12-22T04:32:02Z · dev-1e.1.land] DISCOVERED ISSUE: dev-1e.1 landing reviewed f466f6f7 against Mac cc531abc. CapturePanelModel.isValidSaseDirectiveExpansion and the undo arm accept only a four-byte suffix ending in space. The three-byte se: with cursor +3 for MACHINE is discarded. The current line.contains fallback can also prevent the sigil spacing rewrite. Please cover those machine-specific paths in bob-cli-122.10. dev-1e.1 will recheck your changes and cover policy/caret eligibility, single-machine existing-space (+4), undo and multiline continuation, preserving the new menu.

[2026-12-22T05:25:03Z · bob-cli-12a--2] DISCOVERED ISSUE: master does not compile its tests since f466f6f7 (bob-cli-122.6). src/native/capture_complete/tests/machines.rs:341 builds a CompleteRequest without the `goto` field that 59e2e985 (bob-cli-12c.1.1) had just added, so rustc stops with E0063 "missing field `goto`". CI run 50977362926 at 9e69e910 failed in lint, test (ubuntu-latest) and test (macos-latest) for this reason. It is not a flake: all three jobs hit the same compile error, and 9e69e910 still has the line unchanged. Likely fix: set `goto` in that initializer the way tests/mod.rs does. Until it lands, no commit can pass full CI, so the daily release train cannot ship. `just install` Mac builds are unaffected because they do not compile tests. Found while finishing bob-cli-12a, which did not cause it.

[2026-12-22T05:37:25Z · dev-z.6.1.land] DISCOVERED ISSUE: two sase-bob e2e proofs are stale since this epic's changes. Reproduced by dev-z.6.1.land at sase-bob 4061216, bob-plugins 58aabc22 and Bob d68ca210; first reported in dev-z.6.1.10 #1 and #2. (1) tests/e2e/test_real_sase_gateway.py: 4 of 6 cases fail with KeyError 'token' because tests/e2e/real_sase_gateway.py still reads the single pairing, while ab73836a (bob-cli-122.9) stores one credential per gateway URL. dev-z.6.1.10 saw all 6 pass when Gateway.plugin() reads store['gateways'][0]. (2) tests/e2e/test_crash_suite.py::test_two_writers_refuse_then_busy expects a foreign host to be refused with not_writer, but f7aca8a (bob-cli-122.3) makes that tick end ok. Both need a test update; dev-z.6.1.10 found no product fault. Also, the athena vault still has older block-id-prompt, bob-navigation-hotkeys and bob-snippets copies than bob-plugins 58aabc22, besides the bob-ledger-tools and bob-sase lag in bob-cli-122.7 #4. A dry run refuses bob-navigation-hotkeys because its stamp is an uncommitted build. dev-z.6.1.land deployed nothing. Docs: docs/capture.md still says capture-parse reports grammar revision 53, but ebf4c6ef raised it to 54.

[2026-12-22T06:04:45Z · dev-z.land] From the dev-z landing, on the two bob-plugins failures bob-cli-122.9 proposed (notes 2 and 3). I reproduced both at 5b6fb996, and both start at d838d338 (bob-cli-122.4). (1) bob-sase bundle: 79,052 bytes at b524bc36, 93,002 at d838d338, 93,150 now, against a ceiling of 81,958. (2) scripts/test-editor-update-cpu-performance.cjs 'task-structure providers cache forests...' passes at f2efd950 and fails at d838d338 on anatomyRoles.has('link'). dev-z is not filing tasks for these, so this epic's lander should settle them. Separately, the dev-z landing tale will edit the bracket path in plugins/bob-sase/src/069-card.js and plugins/bob-ledger-tools/styles.css.

[2026-12-22T06:25:22Z · dev-z.land--code] DISCOVERED ISSUE: d838d338 (bob-cli-122.4) removed the Live Preview marks from every link, wire and log-entry row under a task. Only log headers and sase-block rows still get them. Users see this in the vault now: athena runs that Ledger Tools main.js. It is also the cause of the "task-structure providers" failure in 122.9 #3 and note 7 here, so that test is right and should not be changed.

CAUSE: in plugins/bob-ledger-tools/src/264-plugin-task-anatomy-marks.js, the line `if (!widget && row.role !== "log-header") continue;` moved above the builder.add() call for the line decoration. Before d838d338 it came after, so every marked row got its data-bob-anatomy-* attributes first.

FIX: drop that line and skip after the decoration instead: `if ((!widget && row.role !== "log-header") || claimed || onCaret) continue;`. Then npm run build.

EVIDENCE (real Obsidian, `xvfb-run -a node scripts/obsidian-task-anatomy-e2e.cjs`): the "look" group passes at d838d338~1 and fails both Live Preview cases at d838d338 and at 5b6fb996; Reading view passes throughout. With the fix in a scratch copy, all 12 cases pass and so does the task-structure perf case. The dev-z landing did not change this code; it only deployed Ledger Tools 1.190.1 (new bracket path) and bob-sase 0.2.2 to athena.

[2026-12-22T07:33:43Z · dev-1l.1.land] DISCOVERED ISSUE: Corroborating #6 with both dev-1l.1.3 proposals on sase-bob 7675f6b (same failures before that change at 8241452). #1, gateway pairing: the phase reproduced four tests/e2e/test_real_sase_gateway.py failures at tests/e2e/real_sase_gateway.py:179. I checked bob-plugins 73292da0. Since ab73836a (122.9), agentGatewaySaveStore writes a versioned object with gateways[] and defaultKey. Gateway.plugin still takes the sole top-level value as a credential, so pair raises KeyError 'token'. Select the matching URL inside the store and retain the leak assertions. #2, ownership: with Bob d160f5b6 I independently reproduced test_crash_suite.py::test_two_writers_refuse_then_busy at line 292, ok vs refused. Since f7aca8a (122.3) intake partitions by owner_of and skips foreign lines before attempting writes. Verify no foreign claim or vault writes and retain the separate busy-lock assertion. The lost-acknowledgement e2e passes with the same stack. Both cases belong to this routing change.

[2026-12-22T07:43:24Z · dev-1l.1.land] DISCOVERED ISSUE: The 122.3 routing code also materially contributes to the sase-bob 90% coverage failure. Found while auditing dev-1l.1.3 note 4. On pre-bridge 8241452, in a disposable HOME with the source research provider 6d1b34c, just test --ignore=tests/e2e measured 89.33%. Mapping the coverage statements and branch origins to git blame showed 132 misses on 439 opportunities attributed to f7aca8a, including 39 in launch_gate.py (1103 onward), 36 in harvest.py (374 and 2308 onward), 31 in draft.py, and 10 in intake.py. Please cover moved requests and wrong_machine in unit tests. Other historical misses exist too. Rerunning the eight stale cases with corrected expectations in a scratch copy and appending their passing coverage only reached 89.35%. Updating dev-1m assertions alone will not restore this gate. With the dev-1l.1 bridge change and the original stale tests the result improved to 89.36%.

[2026-12-22T12:54:08Z · bob-cli-129.1.land] DISCOVERED ISSUE: bob-cli-129.1.2 #3 corroborates #7 and #8 here. On clean bob-plugins 4ffa0c52 after npm ci and a passing build:check I ran node --test --test-name-pattern='task-structure providers|plugin bundles fit' scripts/test-editor-update-cpu-performance.cjs scripts/test-plugin-bundle-budgets.cjs. Both still fail independently of Today. bob-sase is 92976 bytes against 81958 (11018 over), and anatomyRoles.has('link') is false at line 1872. Keep the link-role assertion and fix the Live Preview behavior introduced in d838d338. These two failures still prevent a green plugin suite.

[2026-12-22T17:08:04Z · bob-cli-122.land] LANDING REVIEW (land agent, 2026-12-22). Bob CLI, the plugins, Mac Capture and the host config match the plan; what remains is one tale in sase-bob and bob-plugins, which also closes this epic.

REMAINING EPIC WORK, all in the tale: phase notes 122.7 #3, 122.9 #2 and #3, 122.11 #4; epic notes #6 to #11; and one NEW DEFECT I found: when a task moves to another machine after its launch was granted but before it ran, sase-bob harvest (_reconcile_grant to _recheck_waiting_grant) puts the request on hold and leaves its bead open. After about 48 hours that bead goes to triage as ready, and approving it would run the work twice. The plan says to drop such a request and close its bead. A five-line check in _reconcile_grant fixes it; probes with the fake vault and with real bob show the drop, the revoked grant, the settled note and the closed bead. The fake vault hid part of this: its dispatch_update checks the task's owner, but bob checks the claiming note's dispatch_host.

… and 2826 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-122.1](bob-cli-122.1.md) | Read and write a machine on the recipe fence | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.10](bob-cli-122.10.md) | Bring the machine menu to Bob Mac Capture | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.11](bob-cli-122.11.md) | Check the whole flow on both machines | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-122.2](bob-cli-122.2.md) | Give every request one owning machine | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.3](bob-cli-122.3.md) | Make sase-bob work only on its own machine's tasks | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-122.4](bob-cli-122.4.md) | Keep and show the machine in Obsidian | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.5](bob-cli-122.5.md) | Accept a machine in the capture recipe marker | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.6](bob-cli-122.6.md) | Offer the machine menu while typing | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.7](bob-cli-122.7.md) | Install everywhere and turn on routing | ✓ closed | small | 2026-12-21 | 1 | 1 |
| [bob-cli-122.8](bob-cli-122.8.md) | Prove one task runs on apollo | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [bob-cli-122.9](bob-cli-122.9.md) | Follow and answer apollo runs from Obsidian | ✓ closed | medium | 2026-12-21 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-122: Send Bob agent tasks to a chosen machine [closed]"]
    n1["bob-cli-122.1: Read and write a machine on the recipe fence [closed]"]
    n2["bob-cli-122.10: Bring the machine menu to Bob Mac Capture [closed]"]
    n3["bob-cli-122.11: Check the whole flow on both machines [closed]"]
    n4["bob-cli-122.2: Give every request one owning machine [closed]"]
    n5["bob-cli-122.3: Make sase-bob work only on its own machine's tasks [closed]"]
    n6["bob-cli-122.4: Keep and show the machine in Obsidian [closed]"]
    n7["bob-cli-122.5: Accept a machine in the capture recipe marker [closed]"]
    n8["bob-cli-122.6: Offer the machine menu while typing [closed]"]
    n9["bob-cli-122.7: Install everywhere and turn on routing [closed]"]
    n10["bob-cli-122.8: Prove one task runs on apollo [closed]"]
    n11["bob-cli-122.9: Follow and answer apollo runs from Obsidian [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n1 -.-> n4
    n1 -.-> n6
    n1 -.-> n7
    n2 -.-> n3
    n4 -.-> n5
    n4 -.-> n9
    n4 -.-> n11
    n5 -.-> n9
    n6 -.-> n9
    n6 -.-> n11
    n7 -.-> n8
    n8 -.-> n2
    n9 -.-> n10
    n10 -.-> n2
    n11 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-122.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.1/README.md) | [bob-cli-122.1](bob-cli-122.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.10.md) | [bob-cli-122.10](bob-cli-122.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.11](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md) | [bob-cli-122.11](bob-cli-122.11.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.2/README.md) | [bob-cli-122.2](bob-cli-122.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md) | [bob-cli-122.3](bob-cli-122.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.4/README.md) | [bob-cli-122.4](bob-cli-122.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.5/README.md) | [bob-cli-122.5](bob-cli-122.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md) | [bob-cli-122.6](bob-cli-122.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md) | [bob-cli-122.7](bob-cli-122.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md) | [bob-cli-122.8](bob-cli-122.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md) | [bob-cli-122.9](bob-cli-122.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.land.md) | [bob-cli-122](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f32d54b`](https://github.com/bobs-org/bob-cli/commit/f32d54b74c8842dbf7ee6ef928a7f78f5660d796) | feat(agents): parse and write named machines on SASE fences | [bob-cli-122.1](bob-cli-122.1.md) | 2026-12-21 17:22:37 EST |
| bob-cli | [`203dbe4`](https://github.com/bobs-org/bob-cli/commit/203dbe4adeec8960dcab0a0b743235ee362c2cdd) | feat(agents)!: route requests by machine owner | [bob-cli-122.2](bob-cli-122.2.md) | 2026-12-21 18:02:41 EST |
| bob-plugins | [`bob-plugins@d838d33`](https://github.com/bobs-org/bob-plugins/commit/d838d33879bcd56eb01565e95172c0bc3479bd70) | feat(plugins): thread sase machine through fences, recipes, and pills | [bob-cli-122.4](bob-cli-122.4.md) | 2026-12-21 18:47:46 EST |
| bob-cli | [`ebf4c6e`](https://github.com/bobs-org/bob-cli/commit/ebf4c6ef6975070d640c4f3590bfd46a8cbe32df) | feat(capture)!: route SASE recipes to configured machines | [bob-cli-122.5](bob-cli-122.5.md) | 2026-12-21 20:00:51 EST |
| bob-plugins | [`bob-plugins@ab73836`](https://github.com/bobs-org/bob-plugins/commit/ab73836a049fa041f970edf959daf94c113e123b) | feat(agents): name the machine on agent chips and route gate answers to it | [bob-cli-122.9](bob-cli-122.9.md) | 2026-12-21 20:02:44 EST |
| chezmoi | [`chezmoi@659fa3d`](https://github.com/bbugyi200/dotfiles/commit/659fa3d5e0ed58512d8b176db262234f0df5fa66) | feat(bob): route #agent tasks to athena or apollo | [bob-cli-122.7](bob-cli-122.7.md) | 2026-12-21 21:03:32 EST |
| bob-cli | [`f466f6f`](https://github.com/bobs-org/bob-cli/commit/f466f6f7c65ebf1308b1077c20825c379abed1ad) | feat(capture)!: offer the machine menu while typing | [bob-cli-122.6](bob-cli-122.6.md) | 2026-12-21 23:27:49 EST |
| bob-mac-capture | [`bob-mac-capture@a78a96f`](https://github.com/bobs-org/bob-mac-capture/commit/a78a96f8f9266580e05a3094f2c71c65115854e8) | feat(capture): choose a SASE machine from the capture panel | [bob-cli-122.10](bob-cli-122.10.md) | 2026-12-22 04:04:48 EST |
| bob-cli | [`c633921`](https://github.com/bobs-org/bob-cli/commit/c6339215dc832482b0ffa163c7ce27a6b3c615c8) | docs(memory): define Agent Machine and retire part of the SASE capture record | [bob-cli-122.11](bob-cli-122.11.md) | 2026-12-22 06:43:08 EST |
| bob-plugins | [`bob-plugins@38ee9ba`](https://github.com/bobs-org/bob-plugins/commit/38ee9bab7fcade890ae6659e62a6fdad7bb89a8c) | fix(bob-ledger-tools): restore line marks on every task anatomy row | [bob-cli-122](README.md) | 2026-12-22 13:48:16 EST |
| bob-cli--plans | [`bob-cli--plans@6dc12af`](https://github.com/bobs-org/bob-cli--plans/commit/6dc12afe9b190b4a86f8023ed93540a5f02a3b6d) | chore(plans): mark the agent machine routing plan done | [bob-cli-122](README.md) | 2026-12-22 13:50:02 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pl--code][1] | Checking epic overlap and daily_caps decision before landing bob-cli-123 | 1 |
| read-by | [agent:bob-cli-122.1][2] | Need parent epic notes and whether earlier envelope work exists | 1 |
| read-by | [agent:bob-cli-122.11][3] | Need the epic notes and sibling phase leftovers before live drills | 1 |
| read-by | [agent:bob-cli-122.3][4] | Need parent epic plan, phases, and notes for phase 3 context | 1 |
| read-by | [agent:bob-cli-122.6][5] | See remaining phases and notes before recording follow-ups | 2 |
| read-by | [agent:bob-cli-122.7][6] | Check epic notes and sibling phase state | 1 |
| read-by | [agent:bob-cli-122.9][7] | Need sibling phases status and notes | 2 |
| read-by | [agent:bob-cli-125.1.2--2][8] | Is the machines.rs compile break from f466f6f7 already noted on its epic? | 1 |
| read-by | [agent:bob-cli-12t--code][9] | Check epic scope for the bob-sase bundle growth | 2 |
| read-by | [agent:research.a5.plan--code][10] | Check whether the d838d338 test failures are already noted | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1pl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md
[8]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-125.1.2.md
[9]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12t.md
[10]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a5.plan.md

<!-- sase:referenced-by:end -->
