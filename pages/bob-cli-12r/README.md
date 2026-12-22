# Bead: bob-cli-12r — Exclude links inside list-item code fences from the Obsidian TODAY budget

[Bead Pages](../README.md) / bob-cli-12r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-129.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-129.1.land/README.md) · **Size:** medium
**Created:** 2026-12-22 07:54:33 EST

## Description

The Obsidian badge reader predates the Today selector change. planFenceMarker accepts at most three leading spaces and requires the delimiter immediately afterward, missing a list marker before the opening fence and the indented closer. Compare with markdown::fenced_lines in Rust. Align opening and closing recognition without swallowing later real links. Review the shared callers of planFencedLines (Today, progress, clocks, home chips, and task/link rendering). Add regressions including an ordinary fence, a list-item fence and a real link after the closer. Remove the T5 margin substitution from scripts/test-ledger-tools-today-attention.cjs once the unmodified canonical vector passes, and retire the exception in bob-cli docs/walks.md. Keep t driven by its own badge. No change to Rust counting or walk membership rules.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-ledger-tools/src/050-plan-budget.js planFenceMarker / planFencedLines`

At bob-plugins 4ffa0c52, run the verbatim T5 test in scripts/test-ledger-tools-today-attention.cjs and inspect badge.links at max_links 2, or run the T5 vector with text.replace(LIST_FENCE, MARGIN_FENCE) replaced by text. I got 3/2 from api.planBudget vs 2/2 from bob walks, bob plan and capture-pomodoros --tasks at 70f7281. The parser is byte-identical to 58aabc22 before bob-cli-129.1.2.

The badge and selector both warn that the plan is one link over when a code sample is the only extra link.

## References

- file:explicit:84c0dee63482fb1458e9b76a

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12r: Exclude links inside list-item code fences from the Obsidian TODAY budget [open]"]
```
