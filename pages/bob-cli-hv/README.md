# Bead: bob-cli-hv — Mac CaptureRelationFlipAliasTests equals-in-editor rewrite times out waiting for the Linked-from picker under CI load

[Bead Pages](../README.md) / bob-cli-hv

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-hl.5.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.5.1.land.md) · **Size:** large
**Created:** 2026-11-06 07:41:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-h7][1] | Same macOS CI Test step; h7 owns the deterministic baseline failures, this is a separate timing flake |
| related | [bead:bob-cli-jb][2] | Sibling Mac fake-bob rewrite-timing flake under CI load, different test and unconfirmed shared cause |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-h7/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jb/README.md

<!-- sase:links:end -->

## Description

Observed by the bob-cli-hl.5.1 lander on bob-mac-capture tree 922561578967e4120c4d6ac5467a2d09dbe33b7d (identical tree on two SHAs):

- FAIL: master a3e533b9ec57855be534ac4d96b8bcd7cb8194bf, macOS CI run 42216904060 (2026-11-06T12:20Z):
  `CaptureRelationFlipAliasTests.swift:222: failed - Condition not met before timeout` (5.159 s) waiting for `textView.string == "New task ~~" && model.picker?.source == .linkedFrom` after typing `=` into `New task ~`.
- PASS: CI snapshot 04041733ce1334db799fa3cdf93c7c94eba8a1da (same tree), run 42212293089.
- PASS: pre-epic master 6f4e279 run 42161345004 and 9578c66 run 42209303483.

Fail rate observed: 1 of 4 recent full macOS suite runs; only in the full parallel suite on the GitHub macOS 26 runner. Not reproduced serially (no Mac XCTest available off CI). Root cause not confirmed: the wait spans a fake-bob `capture-rewrite --cursor 11` round trip plus the Links picker opening, so either a slow process spawn under load or a lost/stale rewrite reply could explain it. Check the recorded fake-bob argv and the rewrite-generation guard before raising any timeout.

---

\## Flake report

- **Test:** `Tests/BobMacCaptureTests/CaptureRelationFlipAliasTests.swift::testEqualsInEditorOpensLinkedFromViaRewrite`
- **Repro:** `swift test --filter CaptureRelationFlipAliasTests (macOS CI full suite, bob-mac-capture)`

Observed by the bob-cli-hl.5.1 lander on bob-mac-capture tree 922561578967e4120c4d6ac5467a2d09dbe33b7d (identical tree on two SHAs):

- FAIL: master a3e533b9ec57855be534ac4d96b8bcd7cb8194bf, macOS CI run 42216904060 (2026-11-06T12:20Z):
  `CaptureRelationFlipAliasTests.swift:222: failed - Condition not met before timeout` (5.159 s) waiting for `textView.string == "New task ~~" && model.picker?.source == .linkedFrom` after typing `=` into `New task ~`.
- PASS: CI snapshot 04041733ce1334db799fa3cdf93c7c94eba8a1da (same tree), run 42212293089.
- PASS: pre-epic master 6f4e279 run 42161345004 and 9578c66 run 42209303483.

Fail rate observed: 1 of 4 recent full macOS suite runs; only in the full parallel suite on the GitHub macOS 26 runner. Not reproduced serially (no Mac XCTest available off CI). Root cause not confirmed: the wait spans a fake-bob `capture-rewrite --cursor 11` round trip plus the Links picker opening, so either a slow process spawn under load or a lost/stale rewrite reply could explain it. Check the recorded fake-bob argv and the rewrite-generation guard before raising any timeout.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-hv: Mac CaptureRelationFlipAliasTests equals-in-editor rewrite times out waiting for the Linked-from picker under CI load [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-hl.5.1.land--4][1] | Need accepted baseline evidence for equals rewrite timeout flake | 2 |
| read-by | [agent:bob-cli-hn.land][2] | Check status of tracker referenced by bob-cli-hn child follow-ups | 1 |
| read-by | [agent:bob-cli-j6.land--2][3] | Check whether the Mac alias-test flakes seen in the j6 gate are the same root cause as this CI-load flake | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hl.5.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-hn.land.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-j6.land.md

<!-- sase:referenced-by:end -->
