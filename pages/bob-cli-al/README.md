# Bead: bob-cli-al — Relation card can commit a previous label while new suggestions are pending

[Bead Pages](../README.md) / bob-cli-al

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-aj.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-aj.land.md) · **Size:** small
**Created:** 2026-10-21 09:58:13 EDT · **Closed:** 2026-10-24 07:27:05 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-a2][1] | Stale suggestion behavior originates in a85b1f86 from the closed relation-card epic |
| related | [bead:bob-cli-aj][2] | Found during aj landing; same relation-card file, separate pre-existing suggestion race |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-a2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-aj/README.md

<!-- sase:links:end -->

## Description

Proposing bead: bob-cli-aj (land agent; neither phase proposed this). In bob-mac-capture bf40f48, updateRelationLabelPromptLabel preserves old suggestions while starting an asynchronous fetch; submitRelationLabelPrompt then unconditionally selects the first typed candidate, without checking it matches authoredLabel. The response handler also checks only draftSnapshot, not the authored label/request generation or prompt identity. Git blame traces both behaviors to a85b1f86 (closed bob-cli-a2), not aj. Independent portable reproduction extracts the production update/submit methods, stubs a still-pending fetch and the AppKit output sink, seeds typed old, updates to new, then submits: authored=new; committed=|old. This is an extracted-method reproduction, not a macOS UI run. Evidence attached. Fix the request/result identity and invalidate or gate stale candidates; ensure submit uses Bob-authored replacement for the current input. Add delayed/out-of-order response and immediate-Return regressions; compile according to linked AGENTS.md. Searched bug and all-type tasks and weekly sweeps; no semantic duplicate, no active causally related epic.

---

\## Bug

- **Location:** `bob-mac-capture/Sources/BobMacCapture/CapturePanelModel.swift: updateRelationLabelPromptLabel, fetchRelationLabelSuggestions, submitRelationLabelPrompt`

Run the attached Swift harness with swift: it prints authored=new; committed=|old. In app: type old and wait for its typed candidate, change to new, press Return before the new completion response arrives. It inserts |old.

Relation labels can silently differ from what the user just authored; late older responses can also replace current validation and suggestions.

## Notes

[2026-10-24T11:27:05Z · bob-cli-an.6.6.6.land] Verified after removing Swift relationLabelAuthoredReplacement from CapturePanelModel.swift. Submit uses only a fresh bob capture-complete typed row (request generation + exact authoredLabel). Consults disabledReason before any replacement, including empty replacement. Immediate Return records one pendingSubmit and commits once bob supplies a valid replacement; edit, dismissal, different prompt, draft change, or superseding request cancel that intent. Unavailable/failed/old-bob leaves authored input visible with retry/error; never synthesizes |label. CaptureRelationPanelTests cover delayed, out-of-order, immediate Return, edit-after-Return, dismiss/reopen, repeated Return, empty replacement on a disabled row, pending invalid input, whitespace/trailing colon, >40 chars, and punctuation bob refuses. old→new inserts only bob's |new. just portable-check 1555 tests, 0 failures. Scratch AppKit typecheck on mac (kellys-macbook-pro, rsync without .build/.git, bundle.sh --identity '-', just typecheck-tests) PASS BobMacCaptureTests. Thin-client decision honored: no local Swift quoting/validation remains.

## References

- file:explicit:dd078a92f55551184b77dfc7

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-al: Relation card can commit a previous label while new suggestions are pending [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.4][1] | need relation-label-race task scope | 1 |
| read-by | [agent:bob-cli-an.6.6.land][2] | Lander bob-cli-an.6.6: rank candidates for the batch-4 successor epic | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.4/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
