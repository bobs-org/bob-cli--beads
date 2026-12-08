# Bead: bob-cli-vg — Reparent references through one shared residence rule

[Bead Pages](../README.md) / bob-cli-vg

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8b.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8b.plan.md) · **Assignee:** `bob-cli-vg.land`
**Created:** 2026-12-06 21:46:04 EST
**Plan:** [202612/ref\_reparent\_residence\_rule.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/ref_reparent_residence_rule.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_reparent_residence_rule.md

<!-- sase:links:end -->

## Description

Changing where a reference lives is one intuitive, reliable gesture on every surface: every Bob writer that moves a reading task updates the task, the managed embed, and frontmatter `parent:` in one write batch; `bob ref reparent` is the reference-addressed front door; reference-side gestures (Ctrl+Shift+-, Ref Card, Bob Refs) become real reparents; and the scan stops silently reverting `parent:` edits.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-vg.1](bob-cli-vg.1.md) | Shared residence rule in the Rust task-move engine | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.2](bob-cli-vg.2.md) | The bob ref reparent command | ✓ closed | large | 2026-12-06 | 1 | 2 |
| [bob-cli-vg.3](bob-cli-vg.3.md) | bob-cli surfaces, diagnostics, and loud scan reverts | ✓ closed | medium | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.4](bob-cli-vg.4.md) | Archive transplant for done/ reading tasks | ✓ closed | large | 2026-12-06 | 1 | 1 |
| [bob-cli-vg.5](bob-cli-vg.5.md) | JavaScript twin of the residence rule behind Ctrl+Shift+M | ✓ closed | medium | 2026-12-06 | 1 | 0 |
| [bob-cli-vg.6](bob-cli-vg.6.md) | Reference-side gestures in Obsidian | ◐ in_progress | large | 2026-12-06 | 1 | 0 |
| [bob-cli-vg.7](bob-cli-vg.7.md) | Change Parent card in Bob Mac Capture's Refs panel | ✓ closed | large | 2026-12-06 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-vg: Reparent references through one shared residence rule [in_progress]"]
    n1["bob-cli-vg.1: Shared residence rule in the Rust task-move engine [closed]"]
    n2["bob-cli-vg.2: The bob ref reparent command [closed]"]
    n3["bob-cli-vg.3: bob-cli surfaces, diagnostics, and loud scan reverts [closed]"]
    n4["bob-cli-vg.4: Archive transplant for done/ reading tasks [closed]"]
    n5["bob-cli-vg.5: JavaScript twin of the residence rule behind Ctrl+Shift+M [closed]"]
    n6["bob-cli-vg.6: Reference-side gestures in Obsidian [in_progress]"]
    n7["bob-cli-vg.6.1: Reference-side reparent gestures in Obsidian [in_progress]"]
    n8["bob-cli-vg.6.1.1: Reference reparent service and residence picker model [closed]"]
    n9["bob-cli-vg.6.1.2: Shared reference home picker and hotkey/card routing [closed]"]
    n10["bob-cli-vg.6.1.3: Guarded YAML parent offer and final reference contract [closed]"]
    n11["bob-cli-vg.7: Change Parent card in Bob Mac Capture's Refs panel [closed]"]
    n12["bob-cli-vg.7.1: Change Parent in Bob Refs [closed]"]
    n13["bob-cli-vg.7.1.1: Reparent protocol, destination ranking, and card state [closed]"]
    n14["bob-cli-vg.7.1.2: Wire Change Parent into Bob Refs and verify it on macOS [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n6 --> n7
    n7 --> n8
    n7 --> n9
    n7 --> n10
    n0 --> n11
    n11 --> n12
    n12 --> n13
    n12 --> n14
    n1 -.-> n2
    n1 -.-> n5
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n6
    n3 -.-> n11
    n5 -.-> n6
    n8 -.-> n9
    n9 -.-> n10
    n13 -.-> n14
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-vg.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.1/README.md) | [bob-cli-vg.1](bob-cli-vg.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.2.md) | [bob-cli-vg.2](bob-cli-vg.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-vg.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.3.md) | [bob-cli-vg.3](bob-cli-vg.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.4.md) | [bob-cli-vg.4](bob-cli-vg.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.5/README.md) | [bob-cli-vg.5](bob-cli-vg.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.md) | [bob-cli-vg.6](bob-cli-vg.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.6.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.1/README.md) | [bob-cli-vg.6.1.1](bob-cli-vg.6.1.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.6.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.2/README.md) | [bob-cli-vg.6.1.2](bob-cli-vg.6.1.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.6.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.6.1.3/README.md) | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.6.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md) | [bob-cli-vg.6.1](bob-cli-vg.6.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.md) | [bob-cli-vg.7](bob-cli-vg.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-vg.7.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.1.md) | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-vg.7.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.2.md) | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-vg.7.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.7.1.land.md) | [bob-cli-vg.7.1](bob-cli-vg.7.1.md) | 11 |
| [bbugyi200.apollo.bob-cli-vg.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.land/README.md) | [bob-cli-vg](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3fb7344`](https://github.com/bobs-org/bob-cli/commit/3fb73444ffa1487316878d8513247c214aca216b) | feat(task-move): moved reading tasks drag their reference note along | [bob-cli-vg.1](bob-cli-vg.1.md) | 2026-12-06 23:20:16 EST |
| bob-cli | [`54e5f56`](https://github.com/bobs-org/bob-cli/commit/54e5f56fd93e2ec9cf40921188327c2083cbe5e4) | feat(ref): add safe reference reparent command | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 01:14:38 EST |
| bob-cli | [`1300db2`](https://github.com/bobs-org/bob-cli/commit/1300db265884d90c7d564972613cecb684c3ead5) | fix(ref): satisfy reparent check gate | [bob-cli-vg.2](bob-cli-vg.2.md) | 2026-12-07 02:03:54 EST |
| bob-cli | [`4816230`](https://github.com/bobs-org/bob-cli/commit/4816230f2f06bbf469b5289e97860d5ea19dc855) | feat(ref)!: transplant closed archived reading tasks on reparent | [bob-cli-vg.4](bob-cli-vg.4.md) | 2026-12-07 03:06:17 EST |
| bob-cli | [`e0af090`](https://github.com/bobs-org/bob-cli/commit/e0af090414e314adfd24b187bdf766e06b3152ad) | feat(ref): surface reparent on scan, catalog, props, and capture-targets | [bob-cli-vg.3](bob-cli-vg.3.md) | 2026-12-07 03:31:38 EST |
| bob-mac-capture | [`bob-mac-capture@5408dc5`](https://github.com/bobs-org/bob-mac-capture/commit/5408dc511d7de225338c1711823b026e7a581655) | feat(refs): add Change Parent reparent contracts, ranking, and card state | [bob-cli-vg.7.1.1](bob-cli-vg.7.1.1.md) | 2026-12-07 06:48:42 EST |
| bob-cli | [`1ee8252`](https://github.com/bobs-org/bob-cli/commit/1ee82527f73c3235992d8fbf59da26fe20875c0e) | docs(memory): route Ref Card residence through bob ref reparent | [bob-cli-vg.6.1.3](bob-cli-vg.6.1.3.md) | 2026-12-07 08:19:18 EST |
| bob-cli | [`e4db0e7`](https://github.com/bobs-org/bob-cli/commit/e4db0e78a861d8cf8738d09aa707d6c515894140) | docs(glossary): mention Change Parent card in ref panel | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:01:00 EST |
| bob-mac-capture | [`bob-mac-capture@89511f5`](https://github.com/bobs-org/bob-mac-capture/commit/89511f58851c337fa9376b307f94aea8713deeb8) | feat(mac-capture): wire Change Parent card and show detailed move-back footer | [bob-cli-vg.7.1.2](bob-cli-vg.7.1.2.md) | 2026-12-07 10:02:00 EST |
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
| read-by | [agent:bob-cli-vg.5][1] | Need phase and epic notes to check prior work and understand assigned remainder | 1 |
| read-by | [agent:bob-cli-vg.6.1.land--m][2] | Check legend state and unresolved symbols | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-vg.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-vg.6.1.land.md

<!-- sase:referenced-by:end -->
