# Bead: bob-cli-10k.8 — Finish the Bob Refs compatibility check and optional Mac interface

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.8` · **Size:** medium
**Created:** 2026-12-17 10:21:32 EST · **Closed:** 2026-12-17 17:36:16 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

mac: Add JSON compatibility fixtures and, by default, implement and test the Mac actions.

## Notes

[2026-12-17T21:43:29Z · bob-cli-10k.8] Phase work implemented and locally verified: schema-1 agent/agent_url decoding+mapping+menu+copy+inspector in bob-mac-capture with 5-vector fixtures (Tests/Fixtures/refs-list-agent.json); portable swift build clean and swift test 3484 pass / 0 fail on athena; just docs-check passes. Mac host offline so scratch AppKit typecheck skipped; macos-ci-check staged via monitor for the pre-landing gate.

[2026-12-17T22:19:41Z · bob-cli-10k.8--1] macos-ci-check RED on refs tree: Test step failed for snapshot 904e8098 (base 9362f2b, run https://github.com/bobs-org/bob-mac-capture/actions/runs/50165444589). Failing tests: BobMacCaptureTests.CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix and BobMacCaptureTests.CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret. Lint ok, Build ok; Bundle and install gates skipped after Test failure. No fix in this bead: parent f5d357d0 -> 9362f2b diff touches only Refs/refs-docs files, and both failing test files are byte-identical across that range. Both failures are AppKit-hosted capture caret tests, unrelated to agent/agent_url refs work. Bead stays open; landing plus exact-SHA watch belong to the land step.

[2026-12-17T22:19:52Z · bob-cli-10k.8--1] PROPOSED FOLLOW-UP: macOS-only failures in testItemStartBackslashPreservesSeparatedTitleSuffix and testSeparatedSuffixBackspaceRestoresParkedMarkerCaret — both AppKit-hosted capture tests failed on macOS 26 CI for the refs snapshot 904e8098 while the same bead tree passed 3484/3484 portable swift tests on athena Linux; capture test and source files are identical between parent f5d357d0 and bead commit 9362f2b, so the mac failures are independent of the agent/agent_url refs change and need triage by whoever owns capture caret behavior.

[2026-12-17T22:36:16Z · bob-cli-10k.8--esc_d43c7243] Verified landed bob-mac-capture commit 9362f2b9a7e83126df7638dd76257a66a1902f44 (feat(refs): surface synthesis-agent attribution from bob ref list) against plan:202612/ref_agent_sidecar_links.md phase 8 (mac_refs = yes) and decisions:mac-capture-is-a-thin-client. Exact-SHA macOS 26 CI on master (https://github.com/bobs-org/bob-mac-capture/actions/runs/50165344379) and pre-landing snapshot 904e8098e37568cd6d76cbbcd9b55b8f53f4f1f1 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50165444589) both passed Check scripts, Lint Swift formatting, and Build, and ran 6,557 tests (+11 new tests over clean parent f5d357d0's 6,546 tests, 1 skipped) with all 11 new tests and all Refs suites passing (RefsDecodingTests 16/16, RefsModelTests 26/26, RefsCopyTests 32/32, RefsInspectorLoaderTests 39/39). The only 6 assertion failures (CaptureHashAliasTests/testItemStartBackslashPreservesSeparatedTitleSuffix lines 327/329/330/332 and CaptureTypeExpansionHostedTests/testSeparatedSuffixBackspaceRestoresParkedMarkerCaret lines 316-317) reproduce identically on clean parent f5d357d01923d0a5be2584b0a58d3ca343c27d38 (https://github.com/bobs-org/bob-mac-capture/actions/runs/50154275781) and are recorded in note #3 as a PROPOSED FOLLOW-UP. Post-Test CI steps (Bundle, plist/signature, launch smoke, install) skipped after those pre-existing Test failures on both commits; Mac host is offline so scratch bundle/typecheck-tests could not run (AppKit build and tests verified on macOS 26 CI). Also verified just docs-check in bob-mac-capture (all implemented gates passed, 449 passed / 1 skipped), just check-scripts (9+43+9+18 OK), git diff --check f5d357d0..9362f2b9 clean, athena portable swift test (3,484/3,484 in note #1), and sase bead epic-symbols clean in both repos.

## Dependencies

- **Depends on:** [bob-cli-10k.7](bob-cli-10k.7.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.8](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.8.md) | [bob-cli-10k.8](bob-cli-10k.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@9362f2b`](https://github.com/bobs-org/bob-mac-capture/commit/9362f2b9a7e83126df7638dd76257a66a1902f44) | feat(refs): surface synthesis-agent attribution from bob ref list | [bob-cli-10k.8](bob-cli-10k.8.md) | 2026-12-17 16:46:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.7][1] | Confirm downstream phase remains open | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
