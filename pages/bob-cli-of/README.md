# Bead: bob-cli-of — Explicit micro tasks

[Bead Pages](../README.md) / bob-cli-of

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5n.linker.w0` · **Assignee:** `bob-cli-of.land`
**Created:** 2026-11-20 18:05:18 EST · **Closed:** 2026-11-21 11:20:33 EST
**Plan:** [202611/explicit\_micro\_tasks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/explicit_micro_tasks.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/explicit_micro_tasks.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202611/explicit_micro_tasks.md

<!-- sase:links:end -->

## Description

A micro task is an explicit, statusful step under a task: a checkbox bullet without `#task`, nested as deep as needed, rendered as a `⌗⌗`/`⌗⌗⌗` hash run, typed in capture with `..` or Ctrl+G T, ticked while working, audited on the successor card when its owner closes (Done by default, Ctrl+X keeps it open as its own task, Ctrl+Shift+X marks it not done, Space/Tab pulls it in), written by task merges, and promoted to `## Tasks` rows. Every other sub-bullet is a note. bob-cli, bob-plugins, and Bob Mac Capture agree byte for byte through shared vectors.

## Notes

[2026-11-21T16:20:39Z · bob-cli-on.1] req-contract retired this epic: superseded by bob-cli-on per the task requirements plan.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-of.1](bob-cli-of.1.md) | Micro task contract, recognizer, and reader hardening | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.10](bob-cli-of.10.md) | Mac \`..\`, Ctrl+G T, and the hash-run overlay | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.11](bob-cli-of.11.md) | Micro rows on the Mac Pull-In card | ✓ closed | large | 2026-11-20 | 0 | 0 |
| [bob-cli-of.12](bob-cli-of.12.md) | Reviewed migration of step-like loose bullets | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.13](bob-cli-of.13.md) | Glossary term, alias correction, and decision record | ✓ closed | small | 2026-11-20 | 0 | 0 |
| [bob-cli-of.2](bob-cli-of.2.md) | Capture grammar for micro tasks | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.3](bob-cli-of.3.md) | Merge writes micro tasks; split carries them | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.4](bob-cli-of.4.md) | The \`..\` alias and the micro toggle rewrite | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.5](bob-cli-of.5.md) | Micro rows on the capture successor card | ✓ closed | large | 2026-11-20 | 0 | 0 |
| [bob-cli-of.6](bob-cli-of.6.md) | Hash-run rendering and freshness guards in ledger tools | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.7](bob-cli-of.7.md) | Obsidian micro guards, toggle, and split twin | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.8](bob-cli-of.8.md) | Promotion maps micro tasks to tasks and notes to notes | ✓ closed | medium | 2026-11-20 | 0 | 0 |
| [bob-cli-of.9](bob-cli-of.9.md) | Micro rows on the Obsidian successor card | ✓ closed | large | 2026-11-20 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-of: Explicit micro tasks [closed]"]
    n1["bob-cli-of.1: Micro task contract, recognizer, and reader hardening [closed]"]
    n2["bob-cli-of.10: Mac `..`, Ctrl+G T, and the hash-run overlay [closed]"]
    n3["bob-cli-of.11: Micro rows on the Mac Pull-In card [closed]"]
    n4["bob-cli-of.12: Reviewed migration of step-like loose bullets [closed]"]
    n5["bob-cli-of.13: Glossary term, alias correction, and decision record [closed]"]
    n6["bob-cli-of.2: Capture grammar for micro tasks [closed]"]
    n7["bob-cli-of.3: Merge writes micro tasks; split carries them [closed]"]
    n8["bob-cli-of.4: The `..` alias and the micro toggle rewrite [closed]"]
    n9["bob-cli-of.5: Micro rows on the capture successor card [closed]"]
    n10["bob-cli-of.6: Hash-run rendering and freshness guards in ledger tools [closed]"]
    n11["bob-cli-of.7: Obsidian micro guards, toggle, and split twin [closed]"]
    n12["bob-cli-of.8: Promotion maps micro tasks to tasks and notes to notes [closed]"]
    n13["bob-cli-of.9: Micro rows on the Obsidian successor card [closed]"]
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
    n0 --> n12
    n0 --> n13
    n1 -.-> n6
    n1 -.-> n7
    n1 -.-> n10
    n2 -.-> n3
    n3 -.-> n5
    n6 -.-> n8
    n6 -.-> n9
    n7 -.-> n9
    n7 -.-> n11
    n8 -.-> n2
    n9 -.-> n3
    n9 -.-> n13
    n10 -.-> n4
    n10 -.-> n5
    n11 -.-> n4
    n11 -.-> n12
    n12 -.-> n13
    n13 -.-> n5
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-on.1][1] | req-contract must retire canceled epic | 1 |
| read-by | [agent:research.5p.cdx][2] | Understand the canceled micro-tasks epic and its original requirements | 1 |
| read-by | [agent:research.5p.cld][3] | Understand the canceled micro-tasks epic to critique its requirements for sub-task research | 1 |
| read-by | [agent:research.5p.final][4] | Verify canceled micro-tasks epic status and phase states for the consolidated research report | 1 |
| read-by | [agent:research.5p.gem][5] | Read the cancelled micro-tasks epic bead to inspect its requirements and phases | 1 |
| read-by | [agent:research.5p.grk][6] | Need canceled epic status, notes, and why the original micro-tasks work stopped | 1 |
| read-by | [agent:research.5p.mus][7] | research sub-task design needs epic requirements | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-on.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.cdx/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.cld/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.final/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.gem/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.grk/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.5p.mus/README.md

<!-- sase:referenced-by:end -->
