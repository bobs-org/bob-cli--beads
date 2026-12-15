# Bead: bob-cli-ld — Sub-projects move into a

[Bead Pages](../README.md) / bob-cli-ld

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1c6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1c6.md) · **Assignee:** `bob-cli-ld.land`
**Created:** 2026-11-13 10:58:46 EST · **Closed:** 2026-11-14 06:50:07 EST
**Plan:** [202611/subprojects\_catalog\_section.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/subprojects_catalog_section.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/subprojects_catalog_section.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/subprojects_catalog_section.md

<!-- sase:links:end -->

## Description

Every area and project note lists its direct child projects in one bob-owned `> [!projects]` callout under a `## Projects` heading Bryan owns, rendered by Bob Ledger Tools as a card in the notebook/album family. The `🧩 **Sub-projects:**` bullet under `^prj` is retired, and no reader ever mistakes a parent for finished while it still has open children.

## Notes

[2026-11-14T11:50:07Z · 1cd--code] Approved finish_subprojects_catalog_epic plan implemented. Catalog ownership/lifecycle changes, documentation retirement and caps, plugin rebuild/deploy, live-vault dry-run/list verification, scratch selector refusal checks, and tracker triage are recorded on the phases and ld.10. CI outcomes are documented: docs and plugin validation gates passed; Rust fmt/Clippy passed; the known l2 deterministic GCal failure reproduced alone and kl raw pipe-drain failure passed alone after the full-suite failure. No version or changelog edits were made.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-ld.1](bob-cli-ld.1.md) | PROJECTS region spec and generated-heading guards | ✓ closed | small | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.10](bob-cli-ld.10.md) | Docs sweep, decision record, and vault preview | ✓ closed | small | 2026-11-13 | 1 | 0 |
| [bob-cli-ld.2](bob-cli-ld.2.md) | Rust catalog row grammar and dual-format SUBOPEN reader | ✓ closed | medium | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.3](bob-cli-ld.3.md) | Plugin dual-format SUBOPEN reader and conversion guard | ✓ closed | medium | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.4](bob-cli-ld.4.md) | Pure sub-project catalog planner and renderer | ✓ closed | medium | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.5](bob-cli-ld.5.md) | Highlights snapshot renders the projects catalog | ✓ closed | small | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.6](bob-cli-ld.6.md) | bob projects list -f json report | ✓ closed | medium | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.7](bob-cli-ld.7.md) | Guarded projects sync writes the catalog and retires the line | ✓ closed | large | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.8](bob-cli-ld.8.md) | Capture writes the parent catalog row at birth | ✓ closed | medium | 2026-11-13 | 1 | 1 |
| [bob-cli-ld.9](bob-cli-ld.9.md) | Bob Ledger Tools projects catalog card | ✓ closed | large | 2026-11-13 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ld: Sub-projects move into a [closed]"]
    n1["bob-cli-ld.1: PROJECTS region spec and generated-heading guards [closed]"]
    n2["bob-cli-ld.10: Docs sweep, decision record, and vault preview [closed]"]
    n3["bob-cli-ld.2: Rust catalog row grammar and dual-format SUBOPEN reader [closed]"]
    n4["bob-cli-ld.3: Plugin dual-format SUBOPEN reader and conversion guard [closed]"]
    n5["bob-cli-ld.4: Pure sub-project catalog planner and renderer [closed]"]
    n6["bob-cli-ld.5: Highlights snapshot renders the projects catalog [closed]"]
    n7["bob-cli-ld.6: bob projects list -f json report [closed]"]
    n8["bob-cli-ld.7: Guarded projects sync writes the catalog and retires the line [closed]"]
    n9["bob-cli-ld.8: Capture writes the parent catalog row at birth [closed]"]
    n10["bob-cli-ld.9: Bob Ledger Tools projects catalog card [closed]"]
    n11["bob-cli-ld.9.1: Bob Ledger Tools projects catalog card [closed]"]
    n12["bob-cli-ld.9.1.1: Shared projects report service and debounced auto-sync [closed]"]
    n13["bob-cli-ld.9.1.2: Projects catalog card in Reading view and Live Preview [closed]"]
    n14["bob-cli-ld.9.1.3: Real Obsidian acceptance, documentation, and deployment [closed]"]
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
    n10 --> n11
    n11 --> n12
    n11 --> n13
    n11 --> n14
    n1 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n8
    n5 -.-> n7
    n5 -.-> n8
    n6 -.-> n2
    n7 -.-> n10
    n8 -.-> n9
    n8 -.-> n10
    n9 -.-> n2
    n10 -.-> n2
    n12 -.-> n13
    n13 -.-> n14
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-ld.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.1/README.md) | [bob-cli-ld.1](bob-cli-ld.1.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.10](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.10/README.md) | [bob-cli-ld.10](bob-cli-ld.10.md) | 0 |
| [bbugyi200.athena.bob-cli-ld.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md) | [bob-cli-ld.2](bob-cli-ld.2.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.3/README.md) | [bob-cli-ld.3](bob-cli-ld.3.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.4/README.md) | [bob-cli-ld.4](bob-cli-ld.4.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.5/README.md) | [bob-cli-ld.5](bob-cli-ld.5.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.6.md) | [bob-cli-ld.6](bob-cli-ld.6.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.7](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.7.md) | [bob-cli-ld.7](bob-cli-ld.7.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.8.md) | [bob-cli-ld.8](bob-cli-ld.8.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.9.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.9.1.1/README.md) | [bob-cli-ld.9.1.1](bob-cli-ld.9.1.1.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.9.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.9.1.2/README.md) | [bob-cli-ld.9.1.2](bob-cli-ld.9.1.2.md) | 1 |
| [bbugyi200.athena.bob-cli-ld.9.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ld.9.1.3.md) | [bob-cli-ld.9.1.3](bob-cli-ld.9.1.3.md) | 3 |
| [bbugyi200.athena.bob-cli-ld.9.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.9.1.land/README.md) | [bob-cli-ld.9.1](bob-cli-ld.9.1.md) | 0 |
| [bbugyi200.athena.bob-cli-ld.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.land/README.md) | [bob-cli-ld](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2709046`](https://github.com/bobs-org/bob-cli/commit/2709046a2a7912fc19f741e085bfd4e406a2d541) | feat(capture): protect generated project catalog heading | [bob-cli-ld.1](bob-cli-ld.1.md) | 2026-11-13 11:28:53 EST |
| bob-cli | [`86be434`](https://github.com/bobs-org/bob-cli/commit/86be4344ca1fb41169c74df637d25d74ef5624ee) | feat(projects): add dual-format SUBOPEN catalog reader | [bob-cli-ld.2](bob-cli-ld.2.md) | 2026-11-13 12:07:13 EST |
| bob-cli | [`a225953`](https://github.com/bobs-org/bob-cli/commit/a2259538b9785597bb0572c01e6a145c0fce463f) | feat(highlights): render the projects catalog in note snapshots | [bob-cli-ld.5](bob-cli-ld.5.md) | 2026-11-13 12:24:30 EST |
| bob-plugins | [`bob-plugins@7b27f05`](https://github.com/bobs-org/bob-plugins/commit/7b27f051620a4cb90618d50557b74b8c53685e4e) | feat(plugins): add dual-format SUBOPEN catalog reader | [bob-cli-ld.3](bob-cli-ld.3.md) | 2026-11-13 12:30:34 EST |
| bob-cli | [`e8b84e3`](https://github.com/bobs-org/bob-cli/commit/e8b84e311bab32a227816e17bdd3e7fd28d7ebc0) | feat(projects)!: add pure sub-project catalog planner and renderer \[bob-cli-ld.4\] | [bob-cli-ld.4](bob-cli-ld.4.md) | 2026-11-13 13:02:17 EST |
| bob-cli | [`4570a7e`](https://github.com/bobs-org/bob-cli/commit/4570a7ea9e9866c84a8c1a8e2a55ea7a8f870203) | feat(projects): add versioned projects list report | [bob-cli-ld.6](bob-cli-ld.6.md) | 2026-11-13 13:52:49 EST |
| bob-cli | [`7cd5760`](https://github.com/bobs-org/bob-cli/commit/7cd5760320d1c05cccecb8e363918592f9aef549) | feat(projects)!: sync lifecycles and sub-project catalogs via host transaction | [bob-cli-ld.7](bob-cli-ld.7.md) | 2026-11-13 15:17:43 EST |
| bob-plugins | [`bob-plugins@fd3f028`](https://github.com/bobs-org/bob-plugins/commit/fd3f028ce60044ce29af927bf64a2a60c70f536d) | feat(bob-ledger-tools): add shared projects report and auto-sync | [bob-cli-ld.9.1.1](bob-cli-ld.9.1.1.md) | 2026-11-13 15:53:49 EST |
| bob-cli | [`f9b6159`](https://github.com/bobs-org/bob-cli/commit/f9b6159334dff607c681f90382693a0fa36c723a) | feat(capture): list new project notes in the parent Projects catalog at birth | [bob-cli-ld.8](bob-cli-ld.8.md) | 2026-11-13 16:13:44 EST |
| bob-plugins | [`bob-plugins@274f1db`](https://github.com/bobs-org/bob-plugins/commit/274f1dbf0adda86cbb6d52d39947edfc9dbcc2f5) | feat(bob-ledger-tools): render projects catalog card in Reading and Live Preview \[bob-cli-ld.9.1.2\] | [bob-cli-ld.9.1.2](bob-cli-ld.9.1.2.md) | 2026-11-13 16:32:15 EST |
| bob-plugins | [`bob-plugins@703014d`](https://github.com/bobs-org/bob-plugins/commit/703014db87bfa50ee45681a7a0d80c054dfa8db5) | feat(projects): add Obsidian catalog acceptance | [bob-cli-ld.9.1.3](bob-cli-ld.9.1.3.md) | 2026-11-13 17:11:27 EST |
| bob-plugins | [`bob-plugins@fe7ffb7`](https://github.com/bobs-org/bob-plugins/commit/fe7ffb73b77c40db96c5bfba6ac09f72a8f207b6) | fix(projects): wait for Obsidian plugin trust before acceptance | [bob-cli-ld.9.1.3](bob-cli-ld.9.1.3.md) | 2026-11-13 17:47:32 EST |
| bob-plugins | [`bob-plugins@415a33d`](https://github.com/bobs-org/bob-plugins/commit/415a33d7c43cc7e732b430dd3b9a5e294eac7ffe) | fix(projects): preserve catalog folds after editor move | [bob-cli-ld.9.1.3](bob-cli-ld.9.1.3.md) | 2026-11-13 19:52:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cd--code][1] | Review the approved epic before carrying out its land steps | 3 |
| read-by | [agent:bob-cli-ld.1][2] | Need phase notes and the epic design decisions before implementation | 1 |
| read-by | [agent:bob-cli-ld.4][3] | epic scope | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1cd.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.4/README.md

<!-- sase:referenced-by:end -->
