# Bead: bob-cli-nz — Retire period \[!agent\] instruction callouts in favor of brief-carried instructions

[Bead Pages](../README.md) / bob-cli-nz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md) · **Size:** large
**Created:** 2026-11-20 10:52:06 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-ny][1] | Sibling retirement deferred by the same plan; both touch period scaffolds, migrate steps, and docs/periods.md. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ny/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Retire the folded `> [!agent]- Agent instructions · weekly|quarterly|yearly v3` callouts in week, quarter, and year period notes. Since bob-cli-nh.3 (a29a64f6), every `bob periods brief <id>` prints its versioned instructions first (brief v3, Markdown and JSON), and the vault day.md / AGENTS.md pointers tell agents to run `bob periods brief`, so the callouts are a second, drift-prone copy of the same text that also has to be refreshed with `bob periods ensure -R`.

Proposed scope: stop emitting the callout from period scaffolds (`src/native/periods/instructions.rs` and the scaffold goldens), add a dry-run-first `bob periods migrate` (or `ensure`) step that strips existing callouts in one vault_rewrite, decide whether `ensure -R/--refresh-instructions` is retired or kept as a no-op alias, keep the readers that treat the callout as the end of period sections tolerant of notes that still carry it, and update docs/periods.md (callout section, brief section) plus the CLI reference via `just docs-gen`.


plan:202611/period_intentions.md explicitly lists "Retiring the period callouts and the legacy fallback" as Out of scope and asks the adopt phase to record it as a follow-up; bob-cli-nh only moved the callouts to v3. Proposed by bob-cli-nh.8 note #3; triaged by the bob-cli-nh land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nz: Retire period [!agent] instruction callouts in favor of brief-carried instructions [ready]"]
```
