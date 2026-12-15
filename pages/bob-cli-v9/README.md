# Bead: bob-cli-v9 — Bob Mac Capture: render bob's additive project\_cascades receipts and settle warning

[Bead Pages](../README.md) / bob-cli-v9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ux.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md) · **Size:** large
**Created:** 2026-12-06 15:52:16 EST

## Description

\## Feature proposal

Render bob's additive `project_cascades` array in Bob Mac Capture. Since bob-cli-ux, `bob capture -f json` (and `bob task relate`) report a `project_cascades` array (`cascade_canceled` / `cascade_restored` / `cascade_cleared` events with project_name, counts, and rows) whenever a capture cancels or reopens a ^prj and the lifecycle settle cascades. bob's human output prints these lines, and the receipt message already carries the "· takes its N open tasks with it" suffix, but the Mac panel does not show the settle's receipt (for example "⊘ P canceled · took N open tasks with it") or the settle warning. Proposal: show one receipt line per cascade event in the Mac capture result view, reusing bob's strings (decisions:mac-capture-is-a-thin-client).


Proposed by bob-cli-ux.9 (PROPOSED FOLLOW-UP note #4) and listed under "Out of scope" in plan:202612/project_cancel_takes_its_work.md (Mac rendering of project_cascades); the epic kept capture JSON additive so Mac Capture needed no change to keep working. It lives in the bob-mac-capture repo and must be gated on that repo's macOS CI. Triaged by the bob-cli-ux land agent.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-v9: Bob Mac Capture: render bob's additive project_cascades receipts and settle warning [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-ux.land][1] | Check status and links after the timed-out link/update command | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ux.land/README.md

<!-- sase:referenced-by:end -->
