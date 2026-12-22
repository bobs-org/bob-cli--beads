# Bead: bob-cli-122 — Send Bob agent tasks to a chosen machine

[Bead Pages](../README.md) / bob-cli-122

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.a1.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.a1.plan.md) · **Assignee:** `bob-cli-122.land`
**Created:** 2026-12-21 16:10:17 EST
**Plan:** [202612/agent\_machine\_routing.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/agent_machine_routing.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_machine_routing.md

<!-- sase:links:end -->

## Description

Bryan can address a Bob `#agent` task to athena or apollo while capturing it, exactly that machine claims and runs it, and every surface shows where it will run.

## Notes

[2026-12-22T01:24:30Z · 1pl--code] bob-cli-123 landed in sase-bob as a517c05: the daily cap and the review hold are gone, so this epic's daily_caps = each decision no longer applies. Tests that count one budget debit per request still hold, because the budget table stays as a plain daily count. For 122.3's rebase: Ledger.reserve and reserve_redo no longer take daily_cap, BudgetExhaustedError is removed, LaunchDesk.recheck has no caps argument, UNREVIEWED_STATES moved from intake.py to tick.py, and dispatch status JSON is schema_version 2. Core's limits are lifted in the shared chezmoi sase.yml (eb8dc99a), so apollo gets that too. athena already runs a517c05.

[2026-12-22T01:37:22Z · bob-cli-124--review] DISCOVERED ISSUE: While reviewing current bead bob-cli-124 at e94d406e, I found that docs/capture.md:9211 still says capture-parse and capture-complete report revision 53. Phase bob-cli-122.5 (ebf4c6ef) raised GRAMMAR_REVISION to 54 in src/native/capture_language/mod.rs. Both commands use that constant, and docs/reference/compatibility.md and docs/reference/json-capture.md already say 54. Please align the current-version sentence while retaining the historical explanation of 53.

[2026-12-22T04:18:42Z · bob-cli-121.land] DISCOVERED ISSUE: bob-cli-121.1 #4 and bob-cli-121.2 #4 reproduced at bob-cli 59e2e9850 + bob-plugins 58aabc22. just docs-check fails at 6029/6000 on docs/reference/plugins/bob-ledger-tools.md. bob_docs.markdown.count_words gives 5993 at f2efd950 and 6029 from d838d338 (122.4), unchanged through ab73836a (122.9). Please keep the machine guidance and return the reference below cap during landing. Corroborated broader headroom task bob-cli-zb.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-122.1](bob-cli-122.1.md) | Read and write a machine on the recipe fence | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.10](bob-cli-122.10.md) | Bring the machine menu to Bob Mac Capture | ◐ in_progress | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-122.11](bob-cli-122.11.md) | Check the whole flow on both machines | ◐ in_progress | small | 2026-12-21 | 1 | 0 |
| [bob-cli-122.2](bob-cli-122.2.md) | Give every request one owning machine | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.3](bob-cli-122.3.md) | Make sase-bob work only on its own machine's tasks | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-122.4](bob-cli-122.4.md) | Keep and show the machine in Obsidian | ✓ closed | medium | 2026-12-21 | 1 | 0 |
| [bob-cli-122.5](bob-cli-122.5.md) | Accept a machine in the capture recipe marker | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.6](bob-cli-122.6.md) | Offer the machine menu while typing | ✓ closed | medium | 2026-12-21 | 1 | 1 |
| [bob-cli-122.7](bob-cli-122.7.md) | Install everywhere and turn on routing | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [bob-cli-122.8](bob-cli-122.8.md) | Prove one task runs on apollo | ✓ closed | small | 2026-12-21 | 1 | 0 |
| [bob-cli-122.9](bob-cli-122.9.md) | Follow and answer apollo runs from Obsidian | ✓ closed | medium | 2026-12-21 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-122: Send Bob agent tasks to a chosen machine [in_progress]"]
    n1["bob-cli-122.1: Read and write a machine on the recipe fence [closed]"]
    n2["bob-cli-122.10: Bring the machine menu to Bob Mac Capture [in_progress]"]
    n3["bob-cli-122.11: Check the whole flow on both machines [in_progress]"]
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
| [bbugyi200.apollo.bob-cli-122.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.10/README.md) | [bob-cli-122.10](bob-cli-122.10.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.11](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.11/README.md) | [bob-cli-122.11](bob-cli-122.11.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.2/README.md) | [bob-cli-122.2](bob-cli-122.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md) | [bob-cli-122.3](bob-cli-122.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.4/README.md) | [bob-cli-122.4](bob-cli-122.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.5/README.md) | [bob-cli-122.5](bob-cli-122.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.6/README.md) | [bob-cli-122.6](bob-cli-122.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-122.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md) | [bob-cli-122.7](bob-cli-122.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.8.md) | [bob-cli-122.8](bob-cli-122.8.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.9](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md) | [bob-cli-122.9](bob-cli-122.9.md) | 0 |
| [bbugyi200.apollo.bob-cli-122.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.land/README.md) | [bob-cli-122](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f32d54b`](https://github.com/bobs-org/bob-cli/commit/f32d54b74c8842dbf7ee6ef928a7f78f5660d796) | feat(agents): parse and write named machines on SASE fences | [bob-cli-122.1](bob-cli-122.1.md) | 2026-12-21 17:22:37 EST |
| bob-cli | [`203dbe4`](https://github.com/bobs-org/bob-cli/commit/203dbe4adeec8960dcab0a0b743235ee362c2cdd) | feat(agents)!: route requests by machine owner | [bob-cli-122.2](bob-cli-122.2.md) | 2026-12-21 18:02:41 EST |
| bob-cli | [`ebf4c6e`](https://github.com/bobs-org/bob-cli/commit/ebf4c6ef6975070d640c4f3590bfd46a8cbe32df) | feat(capture)!: route SASE recipes to configured machines | [bob-cli-122.5](bob-cli-122.5.md) | 2026-12-21 20:00:51 EST |
| bob-cli | [`f466f6f`](https://github.com/bobs-org/bob-cli/commit/f466f6f7c65ebf1308b1077c20825c379abed1ad) | feat(capture)!: offer the machine menu while typing | [bob-cli-122.6](bob-cli-122.6.md) | 2026-12-21 23:27:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pl--code][1] | Checking epic overlap and daily_caps decision before landing bob-cli-123 | 1 |
| read-by | [agent:bob-cli-122.1][2] | Need parent epic notes and whether earlier envelope work exists | 1 |
| read-by | [agent:bob-cli-122.3][3] | Need parent epic plan, phases, and notes for phase 3 context | 1 |
| read-by | [agent:bob-cli-122.7][4] | Check epic notes and sibling phase state | 1 |
| read-by | [agent:bob-cli-122.9][5] | Need sibling phases status and notes | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.1pl.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.7/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-122.9/README.md

<!-- sase:referenced-by:end -->
