# Bead: bob-cli-w6.1 — bob-cli additive inbox facts, ref-context route ranking, and listen hint

[Bead Pages](../README.md) / [bob-cli-w6](README.md) / bob-cli-w6.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8t.plan.md) · **Assignee:** `bob-cli-w6.1` · **Size:** small
**Created:** 2026-12-09 09:34:13 EST · **Closed:** 2026-12-09 10:41:24 EST
**Plan:** [202612/require\_ref\_capture\_parent\_1.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/require_ref_capture_parent_1.md)

## Description

inbox-facts: add `is_inbox` to every `capture-targets` row; drop inbox rows from empty-query `@` route completion when the draft is a reference; drop `-P mac_inbox` from the unchanged-item listen hint when no route was typed; update the docs. Additive `feat(capture)`, no `!`.

## Notes

[2026-12-09T15:41:24Z · bob-cli-w6.1] Implemented inbox flags, empty-query reference route filtering, default listen hint cleanup, docs, and focused regression tests. Verified cargo check, docs-check, focused tests, and benchmark lanes; just check had only the old listen-hint expectation, updated and its focused test passes.

## Dependencies

- **Blocks:** [bob-cli-w6.2](bob-cli-w6.2.md) ✓ · ⧖ 2026-12-09

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w6.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.1/README.md) | [bob-cli-w6.1](bob-cli-w6.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`c3340e0`](https://github.com/bobs-org/bob-cli/commit/c3340e0440c9f59d93f4f09ddb7b52497025c0a4) | feat(capture): expose inbox facts and rank reference routes | [bob-cli-w6.1](bob-cli-w6.1.md) | 2026-12-09 10:42:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w6.1][1] | Need the phase scope, design file, epic decisions, and prior phase notes before continuing the reserved work | 2 |
| read-by | [agent:bob-cli-w6.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w6.land.md

<!-- sase:referenced-by:end -->
