# Bead: bob-cli-7f — bob-mac-capture lint rejects newline-bearing raw strings in CaptureTogglePresentationTests

[Bead Pages](../README.md) / bob-cli-7f

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-7d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md) · **Size:** small
**Created:** 2026-10-13 11:17:57 EDT · **Closed:** 2026-10-21 12:43:37 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-73][1] | Adjacent Mac capture link-guard rendering; the lint break is in the toggle-presentation fixtures, not the missing renderer |
| related | [bead:bob-cli-7b][2] | 7b introduced the illegal raw strings in 7b87f79 while fixing the guard identifier, then closed with CI still red |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-73/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7b/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `Tests/CaptureCoreTests/CaptureTogglePresentationTests.swift:512,576,588`

bob-mac-capture CI job `macOS 26 SwiftPM` / `Lint Swift formatting` fails while parsing `Tests/CaptureCoreTests/CaptureTogglePresentationTests.swift`. The only errors on SHA `7b87f7926cd739ad738d7c4f2b88197811cd9b9e` (run https://github.com/bobs-org/bob-mac-capture/actions/runs/38419021175) are:

- line 512: `expected '"#' to end string literal` (and the ternary/pattern cascade on 513)
- line 576: same, then `unexpected code in switch case` on 577
- line 588: same, then `unexpected code in switch case` on 589

Those three sites open a dropped-dependencies JSON fixture with a single-line raw string `#" ... "#` that contains newlines. Swift allows newlines only in a multiline raw string (`#""" ... """#`). The `guard` → `linkGuard` rename in `CaptureLinkGuardPresentation.swift` and `CaptureModelTests.swift` is already clean: this run reports no errors in those files.

The same file failed lint on `8f89423` (run 38408350959), `a86eddb` (run 38414162582), and `6345673` (run 38417330907) before this rewrite. Proposed by bob-cli-7d.3 note #1 and bob-cli-7d.4 note #3. bob-cli-7b treated the compile break as its own remaining work, landed `7b87f79`, and closed; the run above is still red. Not caused by the Go To commits: their files contribute zero `error:` lines.

Fix: rewrite the three fixtures as multiline raw strings and re-run the macOS SwiftPM lint job.

---

\## CI failure

- **Node:** `Tests/CaptureCoreTests/CaptureTogglePresentationTests.swift:512,576,588`

Parser errors, not a flake. Run 38419021175 is the only job on 7b87f79 and it fails at Swift parse time on the same three lines every time. The identical file also failed lint on 8f89423, a86eddb, and 6345673. There is no passing rerun on 7b87f79.

## Notes

[2026-10-21T16:43:37Z · 12v] 2026-10-21 audit: all three dropped-dependency fixtures are now standard multiline literals. swiftc -frontend -parse Tests/CaptureCoreTests/CaptureTogglePresentationTests.swift exits 0 on the opened current checkout. This verifies the reported parser failure; it does not claim the unrelated macOS test baseline is green.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-7f: bob-mac-capture lint rejects newline-bearing raw strings in CaptureTogglePresentationTests [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-7d.land][1] | Confirm the new CI task is ready and scoped to the lint failure | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-7d.land/README.md

<!-- sase:referenced-by:end -->
