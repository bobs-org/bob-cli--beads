# Bead: bob-cli-w6 — Require a named parent for queued capture references

[Bead Pages](../README.md) / bob-cli-w6

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.land`
**Created:** 2026-12-09 09:34:13 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/require_ref_capture_parent_1.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md

<!-- sase:links:end -->

## Description

A `bob capture` item that would queue a new reference job must name its parent (`@route`, `@@route`, or `-r route`); otherwise the whole batch refuses with a coded, write-free `ref_parent_required` error. Bob Mac Capture asks for that parent with a picker that never offers an inbox and never takes Esc as permission to use the default. Google Keep pull, library hits, plain URL tasks, and a deliberately typed inbox route keep working as they do today.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w6.1](bob-cli-w6.1.md) | bob-cli additive inbox facts, ref-context route ranking, and listen hint | ✓ closed | small | 2026-12-09 | 1 | 1 |
| [bob-cli-w6.2](bob-cli-w6.2.md) | Bob Mac Capture parent picker that never offers or defaults to an inbox | ✓ closed | medium | 2026-12-09 | 1 | 2 |
| [bob-cli-w6.3](bob-cli-w6.3.md) | bob-cli \`ref\_parent\_required\` planner refusal | ◐ in_progress | medium | 2026-12-09 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w6: Require a named parent for queued capture references [in_progress]"]
    n1["bob-cli-w6.1: bob-cli additive inbox facts, ref-context route ranking, and listen hint [closed]"]
    n2["bob-cli-w6.2: Bob Mac Capture parent picker that never offers or defaults to an inbox [closed]"]
    n3["bob-cli-w6.3: bob-cli `ref_parent_required` planner refusal [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.1/README.md) | [bob-cli-w6.1](bob-cli-w6.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-w6.2](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md) | [bob-cli-w6.2](bob-cli-w6.2.md) | 2 |
| [bbugyi200.apollo.bob-cli-w6.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.3/README.md) | [bob-cli-w6.3](bob-cli-w6.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-w6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.land/README.md) | [bob-cli-w6](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3340e0`](https://github.com/bobs-org/bob-cli/commit/c3340e0440c9f59d93f4f09ddb7b52497025c0a4) | feat(capture): expose inbox facts and rank reference routes | [bob-cli-w6.1](bob-cli-w6.1.md) | 2026-12-09 10:42:50 EST |
| bob-mac-capture | [`bob-mac-capture@da24d76`](https://github.com/bobs-org/bob-mac-capture/commit/da24d7626effa03bde620ebb92549e4e2a887c21) | feat(mac-capture): File-under parent picker card that never offers inbox | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 14:48:33 EST |
| bob-mac-capture | [`bob-mac-capture@4030655`](https://github.com/bobs-org/bob-mac-capture/commit/4030655904234a155619c5a8e22e0b1a6c6fb5e4) | fix(mac-capture): retire alias tip while File-under waits for live preview | [bob-cli-w6.2](bob-cli-w6.2.md) | 2026-12-09 15:57:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.2--7][1] | Confirm parent epic stays open after closing only w6.2 | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.2.md

<!-- sase:referenced-by:end -->
