# Bead: bob-cli-10o — bob-mac-capture macOS CI fails CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix and CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret

[Bead Pages](../README.md) / bob-cli-10o

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10k.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.land/README.md) · **Size:** large
**Created:** 2026-12-17 17:49:23 EST

## Description

Proposed by bob-cli-10k.8--1 (note #3) and verified by bob-cli-10k.8--esc_d43c7243 (note #4). Repo: bob-mac-capture (linked). Both AppKit-hosted tests live in Tests/BobMacCaptureTests/CaptureHashAliasTests.swift:315 and Tests/BobMacCaptureTests/CaptureTypeExpansionHostedTests.swift:296 (added in f9e0fe51). Failing on macOS 26 CI blocks Bundle, plist/signature, launch smoke, and install steps.

---

\## CI failure

- **Node:** `BobMacCaptureTests::CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix, CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret`

Identical 6 assertion failures (CaptureHashAliasTests.swift lines 327/329/330/332 and CaptureTypeExpansionHostedTests.swift lines 316-317) reproduced across three independent macOS 26 CI runs: clean parent f5d357d0 (run 50154275781), pre-landing refs snapshot 904e8098 (run 50165444589), and master 9362f2b9 (run 50165344379). Both tests were added in standalone commit f9e0fe51 (fix(capture): restore caret after peeling type leads); capture source and test files are byte-identical across f5d357d0..9362f2b9.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10o: bob-mac-capture macOS CI fails CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix and CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret [open]"]
```
