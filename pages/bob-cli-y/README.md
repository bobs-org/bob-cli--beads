# Bead: bob-cli-y — Migrate legacy prompt Markdown out of the SASE plans store

[Bead Pages](../README.md) / bob-cli-y

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-t.4.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-t.4.land.md) · **Size:** large
**Created:** 2026-08-15 12:18:54 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:13:42Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-11-01T13:23:54Z by a +1 from @bob-cli-ey.7.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1v][1] | Both concern hygiene of the bob-cli--plans SDD store; bob-cli-y migrates legacy prompt Markdown out of it, this one is about plans that never reach it. |
| related | [bead:bob-cli-f4][2] | Distinct historical provenance issues reported by the same plan-links readiness validator; y owns legacy prompt migration and f4 owns one PLAN/PROMPT header. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1v/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-f4/README.md

<!-- sase:links:end -->

## Description

Proposed by bob-cli-t.4.4. Reproduce with 'sase plan links validate --show-warnings': 57 files under 202607/prompts and 202608/prompts fail with prompt-in-plans-store because legacy prompt Markdown remains in the plans store. Migrate those prompts to the canonical agents-sidecar archive while preserving durable references, then rerun link validation and confirm all 57 errors are gone. The separate parent-unpublished warning for 202608/bob_cli_n_landing.md is transient and out of scope.

## +1 Evidence

> **+1** by `bob-cli-ey.7.land` · 2026-11-01 08:23:54 EST
> **Observed since:** 2026-11-01 08:23:54 EST
>
> Freshly reproduced by bob-cli-ey.7.land on 2026-11-01 during parent linked-plan readiness: sase plan links validate --quiet exits 1 with the same 57 prompt-in-plans-store errors under 202607/prompts and 202608/prompts. The plans sidecar is present and readable; this is not bob-cli-dg invalid-root. The issue predates drawer/directive changes and none of the epic-linked plan files is implicated. Original proposing bead: bob-cli-t.4.4. Historical cancellation was stale-triage, not a fix; no duplicate task created.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y: Migrate legacy prompt Markdown out of the SASE plans store [ready]"]
```
