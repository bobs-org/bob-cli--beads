# Bead: bob-cli-z1 — Requirements carry their birth minute only when it is news

[Bead Pages](../README.md) / bob-cli-z1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9f.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9f.plan.md) · **Assignee:** `bob-cli-z1.land`
**Created:** 2026-12-15 13:16:30 EST
**Plan:** [202612/req\_birth\_minutes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/req_birth_minutes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md

<!-- sase:links:end -->

## Description

A requirement added to a task after the task's own creation session stores one trailing `[created_at:: YYYY-MM-DDTHH:MM]` and renders in Obsidian as a quiet `◇ foobar + 12:24` date mark, a sibling of the task's own `+ 12:12`. Requirements born with their task stay plain. Every writer, reader, row key, and JSON surface stays consistent, so the field never leaks into titles, keys, or Mac text.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-z1.1](bob-cli-z1.1.md) | One semantic key text for req rows | ✓ closed | small | 2026-12-15 | 1 | 2 |
| [bob-cli-z1.2](bob-cli-z1.2.md) | Req-mode resolver, gate, vectors, and docs | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z1.3](bob-cli-z1.3.md) | Clean every Rust reader and add additive JSON | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z1.4](bob-cli-z1.4.md) | The Obsidian renderer | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z1.5](bob-cli-z1.5.md) | Rust writers for capture and merge | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z1.6](bob-cli-z1.6.md) | o/O scaffold and dash-bracket assist | ◐ in_progress | medium | 2026-12-15 | 1 | 0 |
| [bob-cli-z1.7](bob-cli-z1.7.md) | Ctrl+\] translation and promotion strip | ◐ in_progress | small | 2026-12-15 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z1: Requirements carry their birth minute only when it is news [in_progress]"]
    n1["bob-cli-z1.1: One semantic key text for req rows [closed]"]
    n2["bob-cli-z1.2: Req-mode resolver, gate, vectors, and docs [in_progress]"]
    n3["bob-cli-z1.3: Clean every Rust reader and add additive JSON [in_progress]"]
    n4["bob-cli-z1.4: The Obsidian renderer [in_progress]"]
    n5["bob-cli-z1.5: Rust writers for capture and merge [in_progress]"]
    n6["bob-cli-z1.6: o/O scaffold and dash-bracket assist [in_progress]"]
    n7["bob-cli-z1.7: Ctrl+] translation and promotion strip [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n3 -.-> n6
    n4 -.-> n5
    n4 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-z1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md) | [bob-cli-z1.1](bob-cli-z1.1.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md) | [bob-cli-z1.2](bob-cli-z1.2.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md) | [bob-cli-z1.3](bob-cli-z1.3.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.4/README.md) | [bob-cli-z1.4](bob-cli-z1.4.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md) | [bob-cli-z1.5](bob-cli-z1.5.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md) | [bob-cli-z1.6](bob-cli-z1.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md) | [bob-cli-z1.7](bob-cli-z1.7.md) | 0 |
| [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) | [bob-cli-z1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93f8d2b`](https://github.com/bobs-org/bob-cli/commit/93f8d2b090915265e12a23bcaba46f40ec5507a8) | fix(reqs): key req rows by one semantic text so close card and carry agree | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:23 EST |
| bob-plugins | [`bob-plugins@dc823b0`](https://github.com/bobs-org/bob-plugins/commit/dc823b072ebb0170c3c1b9732815d6659f263f82) | fix(reqs): key req rows by one semantic text in every twin | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:59 EST |
