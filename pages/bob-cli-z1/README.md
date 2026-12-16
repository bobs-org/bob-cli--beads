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

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/req_birth_minutes.md

<!-- sase:links:end -->

## Description

A requirement added to a task after the task's own creation session stores one trailing `[created_at:: YYYY-MM-DDTHH:MM]` and renders in Obsidian as a quiet `◇ foobar + 12:24` date mark, a sibling of the task's own `+ 12:12`. Requirements born with their task stay plain. Every writer, reader, row key, and JSON surface stays consistent, so the field never leaks into titles, keys, or Mac text.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-z1.1](bob-cli-z1.1.md) | One semantic key text for req rows | ✓ closed | small | 2026-12-15 | 1 | 2 |
| [bob-cli-z1.2](bob-cli-z1.2.md) | Req-mode resolver, gate, vectors, and docs | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.3](bob-cli-z1.3.md) | Clean every Rust reader and add additive JSON | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.4](bob-cli-z1.4.md) | The Obsidian renderer | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.5](bob-cli-z1.5.md) | Rust writers for capture and merge | ✓ closed | medium | 2026-12-15 | 1 | 1 |
| [bob-cli-z1.6](bob-cli-z1.6.md) | o/O scaffold and dash-bracket assist | ✓ closed | medium | 2026-12-15 | 1 | 2 |
| [bob-cli-z1.7](bob-cli-z1.7.md) | Ctrl+\] translation and promotion strip | ✓ closed | small | 2026-12-15 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-z1: Requirements carry their birth minute only when it is news [in_progress]"]
    n1["bob-cli-z1.1: One semantic key text for req rows [closed]"]
    n2["bob-cli-z1.2: Req-mode resolver, gate, vectors, and docs [closed]"]
    n3["bob-cli-z1.3: Clean every Rust reader and add additive JSON [closed]"]
    n4["bob-cli-z1.4: The Obsidian renderer [closed]"]
    n5["bob-cli-z1.5: Rust writers for capture and merge [closed]"]
    n6["bob-cli-z1.6: o/O scaffold and dash-bracket assist [closed]"]
    n7["bob-cli-z1.7: Ctrl+] translation and promotion strip [closed]"]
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
| [bbugyi200.apollo.bob-cli-z1.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md) | [bob-cli-z1.2](bob-cli-z1.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md) | [bob-cli-z1.3](bob-cli-z1.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.4/README.md) | [bob-cli-z1.4](bob-cli-z1.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md) | [bob-cli-z1.5](bob-cli-z1.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-z1.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md) | [bob-cli-z1.6](bob-cli-z1.6.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md) | [bob-cli-z1.7](bob-cli-z1.7.md) | 2 |
| [bbugyi200.apollo.bob-cli-z1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.land/README.md) | [bob-cli-z1](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`93f8d2b`](https://github.com/bobs-org/bob-cli/commit/93f8d2b090915265e12a23bcaba46f40ec5507a8) | fix(reqs): key req rows by one semantic text so close card and carry agree | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:23 EST |
| bob-plugins | [`bob-plugins@dc823b0`](https://github.com/bobs-org/bob-plugins/commit/dc823b072ebb0170c3c1b9732815d6659f263f82) | fix(reqs): key req rows by one semantic text in every twin | [bob-cli-z1.1](bob-cli-z1.1.md) | 2026-12-15 14:24:59 EST |
| bob-cli | [`f503e0b`](https://github.com/bobs-org/bob-cli/commit/f503e0b7d78c1a956c5604817d41c3127e1ec6f7) | feat(reqs): add the req birth-minute resolver, placer, gate, and shared vectors | [bob-cli-z1.2](bob-cli-z1.2.md) | 2026-12-15 15:33:54 EST |
| bob-plugins | [`bob-plugins@0e453ee`](https://github.com/bobs-org/bob-plugins/commit/0e453ee738465bc9f1f90f42bcca62388ad4c616) | feat(reqs): render the req birth-minute date mark and twin its resolver in every plugin | [bob-cli-z1.4](bob-cli-z1.4.md) | 2026-12-15 16:14:27 EST |
| bob-cli | [`1ca8a2f`](https://github.com/bobs-org/bob-cli/commit/1ca8a2f5e8c9495086bd1caad1642f6ad18508e1) | feat(reqs): show req birth minutes as additive JSON, clean every req text, and repair them in tidy | [bob-cli-z1.3](bob-cli-z1.3.md) | 2026-12-15 17:09:47 EST |
| bob-cli | [`2e0f627`](https://github.com/bobs-org/bob-cli/commit/2e0f62770bcaa18c2c2a4abb32c035798b1a38a5) | docs(reqs): document the Obsidian o/O and - \[ req birth-minute writers | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:07:27 EST |
| bob-plugins | [`bob-plugins@4d3394b`](https://github.com/bobs-org/bob-plugins/commit/4d3394bd6a862b1e9f7e76b4aa37be14b531debc) | feat(reqs): stamp req birth minutes from o/O scaffolds and the - \[ assist | [bob-cli-z1.6](bob-cli-z1.6.md) | 2026-12-15 18:08:17 EST |
| bob-cli | [`3fe8332`](https://github.com/bobs-org/bob-cli/commit/3fe83329a306b25fdb249adb94c16d386b767097) | feat(capture): stamp requirement roots added to existing tasks and merge heads with their birth minute | [bob-cli-z1.5](bob-cli-z1.5.md) | 2026-12-15 20:04:36 EST |
| bob-cli | [`b425618`](https://github.com/bobs-org/bob-cli/commit/b425618d91ba98b8695ff92eec208e955f873108) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:09:27 EST |
| bob-plugins | [`bob-plugins@b115090`](https://github.com/bobs-org/bob-plugins/commit/b1150904f87414ad3f228d7a54c1fb848a5cb8dc) | feat(reqs): translate note leads to req birth minutes on Ctrl+\] and keep them on carry stubs | [bob-cli-z1.7](bob-cli-z1.7.md) | 2026-12-15 21:13:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-z1.1][1] | Need epic context and notes | 2 |
| read-by | [agent:bob-cli-z1.2][2] | Need epic notes and phase list | 1 |
| read-by | [agent:bob-cli-z1.3][3] | Need epic notes and phase list | 1 |
| read-by | [agent:bob-cli-z1.5][4] | Epic context and notes | 2 |
| read-by | [agent:bob-cli-z1.6][5] | epic context and notes | 1 |
| read-by | [agent:bob-cli-z1.7][6] | Check sibling phase status and notes for epic | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.3/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.5/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.6/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-z1.7/README.md

<!-- sase:referenced-by:end -->
