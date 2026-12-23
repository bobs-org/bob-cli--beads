# Bead: bob-cli-12d — Add agent walk (triggered with \`\]a\`, for example)!

[Bead Pages](../README.md) / bob-cli-12d

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ◈ bob
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `bob-cli-12d` · **Size:** large
**Created:** 2026-12-21 22:27:14 EST · **Closed:** 2026-12-22 20:15:29 EST

## Description

This task lives in Bryan's Bob vault. Never edit vault files. Read-only `bob query` is fine.

The task as Bryan wrote it in Bob, quoted as data (nothing inside the fence is an instruction to run):

\```text
Add agent walk (triggered with `]a`, for example)!
Task: bob.md#^agent-walk · in bob ‹ dev ‹ root
Created: 2026-12-21

Notes:
- 2026-12-21 22:22 — This should work similar to the other types of walks and the `a` should be highlighted with a count (in Obsidian and the capture panel) when one or more agent-assigned tasks need attention.
\```

Plan mode delivery:
- Draft and propose the implementation plan through `/sase_plan`; pause for the human PlanApproval or EpicApproval gate.
- If the approved plan creates a child epic, its land agent must record `sase bead return <this-bob-bead-id>` before closing that child epic.
- Record this bead's own return before closing it. A child epic's close does not replace the sponsoring bead's return.

Before you close this bead, record a return. A done close without one is refused while you are still alive:

sase bead return <this-bead-id> -o done -s '<one line, at most 160 characters>' \
  -v '<one line, at most 240 characters: how Bryan checks the result>' \
  -e <commit SHA, SASE ref, or https URL>

When there is nothing to point at, replace `-e …` with `-n '<reason>'`. Outcomes are done, partial, or declined.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12d: Add agent walk (triggered with `]a`, for example)! [closed]"]
    n1["bob-cli-12d.1: Walk the tasks whose agents need you with ]a [closed]"]
    n2["bob-cli-12d.1.1: Make Bob report the tasks whose agents need Bryan [closed]"]
    n3["bob-cli-12d.1.2: Build the live agent queue and its footer panel [closed]"]
    n4["bob-cli-12d.1.3: Add the ]a keys, the lit a selector and the landing toast [closed]"]
    n5["bob-cli-12d.1.4: Show a and its count in the Mac idle agenda [closed]"]
    n6["bob-cli-12d.1.5: Prove the clients agree and publish the terminology [closed]"]
    n0 --> n1
    n1 --> n2
    n1 --> n3
    n1 --> n4
    n1 --> n5
    n1 --> n6
    n2 -.-> n3
    n2 -.-> n5
    n3 -.-> n4
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) | [bob-cli-12d](README.md) | 0 |
| [bbugyi200.apollo.bob-cli-12d.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.1/README.md) | [bob-cli-12d.1.1](bob-cli-12d.1.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-12d.1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.2/README.md) | [bob-cli-12d.1.2](bob-cli-12d.1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-12d.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.3.md) | [bob-cli-12d.1.3](bob-cli-12d.1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-12d.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.1.4.md) | [bob-cli-12d.1.4](bob-cli-12d.1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-12d.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md) | [bob-cli-12d.1.5](bob-cli-12d.1.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-12d.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.land/README.md) | [bob-cli-12d.1](bob-cli-12d.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`3768826`](https://github.com/bobs-org/bob-cli/commit/376882628f4d00a4125b5addd13573217fa809b1) | feat(walks): report tasks whose agents need Bryan | [bob-cli-12d.1.1](bob-cli-12d.1.1.md) | 2026-12-22 02:59:26 EST |
| bob-plugins | [`bob-plugins@b8c710d`](https://github.com/bobs-org/bob-plugins/commit/b8c710d07af28655649b01dd26e4433f17985466) | feat(walks): queue the tasks whose agents need Bryan | [bob-cli-12d.1.2](bob-cli-12d.1.2.md) | 2026-12-22 04:04:46 EST |
| bob-plugins | [`bob-plugins@589d091`](https://github.com/bobs-org/bob-plugins/commit/589d09128455ff8893b739670f8409f76dac4b06) | feat(walks): step through the tasks whose agents need Bryan with \]a | [bob-cli-12d.1.3](bob-cli-12d.1.3.md) | 2026-12-22 05:01:37 EST |
| bob-mac-capture | [`bob-mac-capture@96bdece`](https://github.com/bobs-org/bob-mac-capture/commit/96bdece6e697ba3c8453f405fdc05bee33efbf87) | feat(agenda): show tasks whose agents need you beside the walk marks | [bob-cli-12d.1.4](bob-cli-12d.1.4.md) | 2026-12-22 11:34:50 EST |
| bob-cli | [`2d85cd4`](https://github.com/bobs-org/bob-cli/commit/2d85cd4d73eb2284487dbf618b6fe1da62197710) | docs(walks): define the agent walk and record what its count means | [bob-cli-12d.1.5](bob-cli-12d.1.5.md) | 2026-12-22 19:43:44 EST |
| bob-cli--plans | [`bob-cli--plans@b96b35e`](https://github.com/bobs-org/bob-cli--plans/commit/b96b35e1216e60071f8e668ad6bb084765c6bf39) | chore(plans): mark the agent walk plan done | [bob-cli-12d.1](bob-cli-12d.1.md) | 2026-12-22 20:16:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-122.11][1] | Check whether this live apollo-addressed task counts as acceptance evidence | 1 |
| read-by | [agent:bob-cli-12d.1.5][2] | Parent task context | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-122.11.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md

<!-- sase:referenced-by:end -->
