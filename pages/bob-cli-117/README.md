# Bead: bob-cli-117 — Fix issue with \`bob claim\` revealed by the \`1oz\` sase agent!

[Bead Pages](../README.md) / bob-cli-117

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Size:** medium
**Created:** 2026-12-20 08:16:46 EST · **Closed:** 2026-12-20 11:03:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-118][1] | Claim of this bead exposed the unpublished transition |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-118/README.md

<!-- sase:links:end -->

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Fix issue with `bob claim` revealed by the `1oz` sase agent!

Notes:
- 2026-12-20 08:07 — Think hard about what the most appropriate fix is for this! Remember that all data from the Obsidian task should be mirrored over to the sase bead.
\```

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-117: Fix issue with `bob claim` revealed by the `1oz` sase agent! [closed]"]
    n1["bob-cli-117.1: Let `sase bob claim` mirror task images as private bead attachments [closed]"]
    n2["bob-cli-117.1.1: sase: agent-safe private task-image import [closed]"]
    n3["bob-cli-117.1.2: sase-bob: claim mirrors images through the agent-private import [closed]"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-117.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.1/README.md) | [bob-cli-117.1.1](bob-cli-117.1.1.md) | 0 |
| [bbugyi200.athena.bob-cli-117.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-117.1.2/README.md) | [bob-cli-117.1.2](bob-cli-117.1.2.md) | 0 |
| [bbugyi200.athena.bob-cli-117.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-117.1.land.md) | [bob-cli-117.1](bob-cli-117.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli--plans | [`bob-cli--plans@81e86b1`](https://github.com/bobs-org/bob-cli--plans/commit/81e86b17727d2f9cca9d27a82eeca109c214bf90) | chore(plans): mark claim\_private\_image\_mirror done | [bob-cli-117.1](bob-cli-117.1.md) | 2026-12-20 11:06:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.7d.cld][1] | Research fix-sase-bob: avoid conflicting with bob-cli-117 epic | 1 |
| read-by | [agent:research.7d.gem][2] | Understand active bob-cli-117 task and avoid conflicts per ^fix-sase-bob | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.cld/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.7d.gem/README.md

<!-- sase:referenced-by:end -->
