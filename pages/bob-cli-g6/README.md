# Bead: bob-cli-g6 — Rust BlockReason emits the blocked-reason mark key for bob plan and the Mac Capture agenda, with a shared JSON BM vector fixture

[Bead Pages](../README.md) / bob-cli-g6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ft.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ft.land.md) · **Size:** large
**Created:** 2026-11-02 14:02:40 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-66][1] | Idle Pomodoro agenda epic owns the Mac Capture agenda surface that would show the mark |
| related | [bead:bob-cli-ft][2] | Proposing epic: Blocked-reason marks; contract docs/blocked-marks.md holds the BM vectors to move into the fixture |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-66/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ft/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Teach bob-cli's Rust Blocked-reason derivation (the BlockReason used by `bob plan` and the Bob Mac Capture idle agenda / `capture-pomodoros --tasks`) to emit the same display mark key that bob-ledger-tools' api.blockMarks v1 computes for a Blocked [?] #task row: dep, prj, p1-p4, repeat, date, stale, or none (neutral). Use the precedence and digit rules in docs/blocked-marks.md (own_first: own open prerequisite > project blocked > own future date; within date holds recurring > ladder priority > hand; unresolved ids stay neutral). Move the BM conformance vectors from the docs/blocked-marks.md table into a shared JSON vector fixture in bob-cli that both the Rust tests and the bob-plugins scripts/test-ledger-tools-block-marks.cjs suite read, so the two engines cannot drift. Then let `bob plan` Blocked rows and the Mac Capture agenda show the same mark glyph/family as Obsidian.


Epic bob-cli-ft (Blocked-reason marks) explicitly scoped Rust/`bob plan`/Mac Capture adoption out ("Out of scope" in plan 202611/blocked_reason_marks.md, design-lead adjustment 5: a JSON fixture becomes worthwhile only when Rust adopts the mark key) and asked its visual_review phase to record this as a follow-up. It spans bob-cli Rust, bob-mac-capture, and bob-plugins tests, so it needs its own plan.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-g6: Rust BlockReason emits the blocked-reason mark key for bob plan and the Mac Capture agenda, with a shared JSON BM vector fixture [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3b.cld][1] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
