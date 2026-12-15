# Bead: bob-cli-f4 — Historical bob\_cli\_7b\_mac\_compile plan has a noncanonical PLAN provenance link

[Bead Pages](../README.md) / bob-cli-f4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ey.7.land` · **Size:** small
**Created:** 2026-11-01 08:26:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y][1] | Distinct historical provenance issues reported by the same plan-links readiness validator; y owns legacy prompt migration and f4 owns one PLAN/PROMPT header. |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y/README.md

<!-- sase:links:end -->

## Description

On 2026-11-01, sase plan links validate --quiet reports 58 errors: 57 known legacy prompts (corroborated on bob-cli-y) plus one distinct link-kind error in plan:202610/bob_cli_7b_mac_compile.md. Audited artifact read confirms its leading PLAN bullet points to plan:202610/capture_link_drops_blocking_deps.md and duplicates the PARENT link, while validation expects a canonical PROMPT provenance link. Resolve the actual originating prompt and repair this one artifact through the supported plan-link workflow, preserving its parent and durable references. Do not merely rename PLAN to PROMPT while keeping a plan target, weaken validation, or sweep unrelated plan bodies. Search across task types and the last-week task sweep found no semantic duplicate; bob-cli-1v concerns wrong commit trailers and bob-cli-dg concerns absent nested sidecars. None of the 12 active epic scopes causally owns this historical artifact. Small: one known artifact header and its provenance resolution, no product changes.

---

\## Bug

- **Location:** `plan:202610/bob_cli_7b_mac_compile.md provenance header`

Run sase plan links validate --quiet; observe artifact uses PLAN link; expected PROMPT (link-kind) for 202610/bob_cli_7b_mac_compile.md.

The global SDD plan-link validator stays red even though the current drawer epic plan links are valid.

## References

- [plan:202610/bob\_cli\_7b\_mac\_compile.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202610/bob_cli_7b_mac_compile.md)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-f4: Historical bob_cli_7b_mac_compile plan has a noncanonical PLAN provenance link [ready]"]
```
