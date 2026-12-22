# Bead: bob-cli-12h — Mac SaseLspStoreTests CRLF fence reindent test times out waiting for the SASE menu on hosted CI

[Bead Pages](../README.md) / bob-cli-12h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-11y.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11y.land/README.md) · **Size:** large
**Created:** 2026-12-22 01:23:40 EST

## Description

One hosted test, `Tests/BobMacCaptureTests/SaseLspStoreTests.swift:44`, waits six seconds for SASE menu rows after the CRLF fixture document opens and sometimes throws `timedOut("sase menu")`.

Fails:
- bob-mac-capture master run 50949703964 attempt 1 (afc004b1): 6,862 tests, this one failure.
- bob-mac-capture master run 50970567794 (cc531abc): this one failure, 6.267 s. Bundle and install gates were skipped.

Passes on an unchanged tree:
- run 50949703964 attempt 2, same SHA afc004b1: 0.208 s.
- run 50943256428, the pre-commit snapshot with the identical tree: 0.288 s.

Seen only on hosted macOS CI. Not run serially or locally: the Mac has no XCTest. Capturing menu labels, peer state, and the fake server trace on timeout would show which step stalls.

Proposed by bob-cli-11y.7 (note #11) and also reported by bob-cli-11x.7 (note #9). Triaged by the bob-cli-11y land agent. Epic 11y did not touch the SASE menu path.

---

\## Flake report

- **Test:** `BobMacCaptureTests.SaseLspStoreTests::testFenceReindentsAMultilineInsertWithTheStructuralPrefix`
- **Repro:** ``

Failed in master runs 50949703964 attempt 1 (afc004b1) and 50970567794 (cc531abc) with timedOut("sase menu") after about 6.3 s; passed in 0.208 s on attempt 2 of the same SHA and 0.288 s on the identical tree in run 50943256428. Hosted CI only; serial rate unknown.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12h: Mac SaseLspStoreTests CRLF fence reindent test times out waiting for the SASE menu on hosted CI [open]"]
```
