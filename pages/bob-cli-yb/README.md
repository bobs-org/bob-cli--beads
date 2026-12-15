# Bead: bob-cli-yb — Pin the Rust-vs-JS heading-words edge cases (final sigma, non-ASCII digits, U+FEFF/U+0085/U+00A0) in the shared fixture

[Bead Pages](../README.md) / bob-cli-yb

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-y7.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md) · **Size:** small
**Created:** 2026-12-15 00:32:51 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-y7][1] | Follow-up triaged from epic bob-cli-y7's phase notes |
| related | [bead:bob-cli-ya][2] | Both edit tests/fixtures/prose/heading_words.json and its bob-plugins copy; land one before re-copying the other |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-y7/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ya/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-y7.3 (note #2, PROPOSED FOLLOW-UP) and triaged by the bob-cli-y7
land agent. Pin the Rust-vs-JS heading-words edge cases in the shared fixture, so
both engines assert them, not only the plugin.

Today the plugin test (bob-plugins scripts/test-ledger-tools-cabinets-beats.cjs)
asserts these extra edge cases. bob-cli-y7.3 checked the expected values against a
verbatim Rust copy, but bob-cli's own fixture test does not cover them. Add these cases
to bob-cli tests/fixtures/prose/heading_words.json:
- final sigma: "ΟΔΟΣ ΣΑΣ" -> "οδοσ σασ" (per-char lowercase, no final-sigma rule)
- a non-ASCII digit section number: "١. Foo" -> "foo"
- a leading U+FEFF: "﻿1 foo" -> "1 foo"
- a leading U+0085: "\u0085foo" -> "foo"
- U+00A0 after a number: "1 foo" -> "1 foo"
Run `cargo test heading_words` to confirm Rust agrees. Re-copy the fixture unchanged into
bob-plugins scripts/fixtures/prose/heading_words.json, run `npm test`, and drop the
now-redundant plugin-only asserts if they duplicate the fixture. No plugin build
change, so no `bob plugins sync` is needed unless src/ changes.


It is test hardening for epic bob-cli-y7's heading-words parity contract, not a defect:
both engines agree today (0/20000 mismatches in y7.3's differential fuzz). It crosses
both repos and was outside every phase's stated scope, so the lander filed it as a task
instead of extending the landing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-yb: Pin the Rust-vs-JS heading-words edge cases (final sigma, non-ASCII digits, U+FEFF/U+0085/U+00A0) in the shared fixture [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-y7.land][1] | Confirm triage links and status | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-y7.land/README.md

<!-- sase:referenced-by:end -->
