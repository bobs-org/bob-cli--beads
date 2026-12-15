# Bead: bob-cli-8k — bob-mac-capture has no .swift-format config, so agents re-indent whole files between 2 and 4 spaces

[Bead Pages](../README.md) / bob-cli-8k

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-8b.land` · **Size:** small
**Created:** 2026-10-16 11:59:46 EDT · **Closed:** 2026-10-27 11:01:06 EDT

## Description

\## Bug

- **Location:** `bob-mac-capture repo root (missing .swift-format); justfile format-lint`

1. In bob-mac-capture, `ls -a` shows no `.swift-format` config, so `swift format` / `swift-format` use the tool default (2-space indentation).
2. Count leading indentation per tracked Swift file: about 75 files use 4 spaces and 23 use 2 spaces (e.g. Sources/CaptureCore/{CaptureModels,BobProcessClient,BobErrors,BobEnvironment}.swift, Sources/RefsCore/RefsStores.swift, Sources/BobMacCapture/CapturePullInChoice.swift).
3. `git show cb4c01e --stat` (bob-cli-8b.3) reports 11,560 insertions / 10,192 deletions, but `git show cb4c01e --stat -w` reports 1,532 / 164: an agent ran the formatter and re-indented CaptureModels.swift and CaptureModelTests.swift wholesale from 4 to 2 spaces.
Root cause: no repo formatter config, and `just format-lint` / CI lint only warn on indentation, so whichever agent formats a file silently switches its style.


Whole-file re-indents bury real changes in 10k-line diffs, so review and blame stop being useful, and concurrent agents editing the same file get avoidable merge conflicts. Fix: add a `.swift-format` with the majority style (4-space indentation; set lineLength to match existing code), mention it in AGENTS.md, and re-indent the minority files in one dedicated commit so later diffs stay small.

## Notes

[2026-10-27T15:01:06Z · bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land] Resolved by batch-17 phase bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.5. bob-mac-capture aab0211 (merged as dfd4e7b, PR #9) adds .swift-format (indentation 4, tabWidth 4, lineLength 100) and re-indents the 80 two-space minority files in one whitespace-only commit (git diff -w empty), with macOS CI 40490755429 and master 40493057212 green. Lander follow-through: f8a258f (same epic) reintroduced 2-space lines (84 new Indentation findings); e6296bc re-indents only those lines, restoring the per-file baseline (macOS CI 40523881793 green). ed8f3d3 adds the AGENTS.md mention this task requested: .swift-format pins 4-space/100-column style; format only changed lines, never re-indent whole files.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-8k: bob-mac-capture has no .swift-format config, so agents re-indent whole files between 2 and 4 spaces [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.5][1] | Need original Swift format issue, evidence, and acceptance for this phase | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land][2] | Batch-17 lander: need target task description before closing it | 2 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land][3] | Lander: rank successor batch-17 candidates | 1 |
| read-by | [agent:bob-cli-an.6.land][4] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.5.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.6.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.6.6.6.6.6.6.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
