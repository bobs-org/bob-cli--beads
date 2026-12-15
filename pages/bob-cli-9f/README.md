# Bead: bob-cli-9f — Show bob blocked reasons in the Mac Refs inspector

[Bead Pages](../README.md) / bob-cli-9f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-99.land` · **Size:** medium
**Created:** 2026-10-18 16:02:57 EDT

## Description

\## Feature proposal

Decode the optional schema-1 blocked_by reason array and selected task scheduled/priority facts in Bob Mac Capture RefsCore; show wake date, open prerequisite titles, and blocked-project context in the Refs inspector, using bob-provided facts and a graceful older-bob fallback. Source: bob-cli-99.4 note 1 and plan:202610/reading_board.md. Rust RefRow already exposes the fields; current RefsCore ignores blocked_by. Preserve existing reading lanes, actions, and the in-progress bob-cli-9d Newest mode; compile portable and changed macOS targets under that repo AGENTS.md.

The Reading Board epic expressly excludes Bob Mac Capture changes; additive JSON compatibility is already provided. This is a bounded decoder/presentation addition, not a defect or remaining Reading Board acceptance.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-9f: Show bob blocked reasons in the Mac Refs inspector [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.land][1] | Lander bob-cli-an.6 obsolescence sweep | 1 |
| read-by | [agent:research.3b.cld][2] | Ranking open task beads; list JSON omitted these descriptions | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.3b.cld/README.md

<!-- sase:referenced-by:end -->
