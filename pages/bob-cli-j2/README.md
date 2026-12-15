# Bead: bob-cli-j2 — Period reviews v2 follow-ons: stale-parent problem, brief truncation notice, quarter Shipped lines, releases/decisions/research in briefs

[Bead Pages](../README.md) / bob-cli-j2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ac](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ac.md) · **Size:** large
**Created:** 2026-11-09 10:11:06 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-gp][1] | Monday automation should wait for v2 drafts; these follow-ons improve the brief it would use |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-gp/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Land the remaining items of research:202611/period_review_instructions_v2/period_review_instructions_v2.md that were outside the first v2 change (which landed A1, A2, A4, callout v2, and brief v2 C1–C4):

- **A3** `bob periods list -p` flags a stale parent: a parent drafted before a child, or a child's Headline changed after the parent's draft (`src/native/periods/problems.rs`). Q3 was drafted before its weeks, and its Headline is now false.
- **C5** Truncation honesty: when `enforce_budget` in `src/native/periods/brief.rs` drops prose or caveats, say so in the brief.
- **C6** Quarter brief: for each week, add its first Shipped line after the Headline, so the weekly "what shipped" signal reaches the quarter. The quarterly v2 callout currently tells the agent to open weekly notes to read Shipped lines.
- **D1** Releases and decisions in the brief (titles only): tags/releases in configured repos within the span, and decision records dated in the span. Do not have the agent run git log itself.
- **D2** Research read: titles of `#ref` tasks completed in the span, grouped by project.
- **D3** Provenance: stamp brief and instruction versions on each draft.

Also: vault period notes refreshed to callout v2 on 2026-11-09 (vault commit cf0e7a67d) were wrapped before code spans became unbreakable, so a few carry a code span split across two `>` lines. They pick up the fixed wrap at the next INSTRUCTIONS_VERSION bump.

The first v2 change shipped the recommended scope (A1–A2, B, C1–C4); the report marks A3–A4, C5–C6, and D as follow-ons, and D1 couples the vault to other repos, which Bryan should decide on.

---

\## Feature proposal

Land period_review_instructions_v2 items A3, C5, C6, and D1–D3 (stale-parent problem, truncation notice, quarter Shipped lines, releases/decisions/research/provenance in briefs).

The report's recommended first change was A1–A2, callout v2, and brief C1–C4; it lists A3–A4, C5–C6, and D as follow-ons, and D1 needs Bryan's call on cross-repo coupling.

## References

- research:202611/period\_review\_instructions\_v2/period\_review\_instructions\_v2.md

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-j2: Period reviews v2 follow-ons: stale-parent problem, brief truncation notice, quarter Shipped lines, releases/decisions/research in briefs [ready]"]
```
