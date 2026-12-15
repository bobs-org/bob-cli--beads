# Bead: bob-cli-c3 — URL dedupe keys and display URLs drop explicit non-default ports (dead port\_or\_known\_default comparison)

[Bead Pages](../README.md) / bob-cli-c3

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.land.md) · **Size:** small
**Created:** 2026-10-25 09:28:31 EDT · **Closed:** 2026-10-25 11:01:34 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-7u][1] | Closed sibling URL-identity defect in the same dedupe_key_for (percent-escape/%40 handling); the port fix must keep its tests green |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-7u/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/native/highlights_ref/clip_url.rs:90 dedupe_key_for; src/native/url_routing/intent.rs:118 display_url`

`dedupe_key_for` (src/native/highlights_ref/clip_url.rs:90-93) appends `:{port}` only when `Some(port) != url.port_or_known_default()`. The url crate's `port()` already returns `None` for a scheme-default port, and `port_or_known_default()` returns the explicit port whenever one is set, so the condition is never true: every explicit non-default port is dropped from the dedupe key. `display_url` in src/native/url_routing/intent.rs:118-122 has the same dead comparison, so display text also drops the port.

Reproduction (url = "2", the crate bob uses), probe run 2026-10-25 by the batch-9 lander:

    https://example.com:8443/a: port()=Some(8443) port_or_known_default()=Some(8443) kept_in_key=false
    https://example.com:443/a:  port()=None       port_or_known_default()=Some(443)  kept_in_key=false
    https://example.com/a:      port()=None       port_or_known_default()=Some(443)  kept_in_key=false

So `https://example.com:8443/a` and `https://example.com/a` produce the same dedupe key. docs/highlights-clip.md (around line 140) promises only that the *default* port is dropped.

Likely fix: keep `if let Some(port) = url.port()` (the url crate already strips default ports) in both places, add unit tests for a non-default port, a spelled-out default port, and no port, and check whether any stored dedupe keys or existing reference notes depend on the current key shape before changing it.

Provenance: first reported, unfixed, in the body of bob-cli commit 1194779f ("docs: clarify reference URL identity and Medium aliases", agent chop.refresh_docs.bob-cli.2). The batch-9 lander (bob-cli-an.6.6.6.5.6.5.5.6.land) independently reproduced it while reviewing post-start drift.


Two different sources on the same host and path but different ports (for example a self-hosted service on :8443 and the site on :443) are treated as the same reference. A clip or import of the second is deduplicated against the first: it is either refused as a duplicate or matched to the wrong reference note. The same bug drops the port from display URLs.

## Notes

[2026-10-25T15:01:34Z · bob-cli-an.6.6.6.5.6.5.5.6.6.land] Fixed by 7e8ffedd (batch-10 phase bob-cli-an.6.6.6.5.6.5.5.6.6.1): dedupe_key_for and display_url now keep url.port(), which already drops scheme-default ports. Lander verified the diff and the unit tests dedupe_key_keeps_explicit_non_default_ports and display_keeps_explicit_non_default_ports, which cover :8443 kept, :443/:80 dropped, no port, cross-port distinctness, and the classifier display. No stored keys depend on the old shape (keys are recomputed at read time), and the sibling bob-cli-7u spelling tests stay green. just check at ba523746: 18 suites, 5657 passed, 0 failed; CI 40201502654 on 633bc3f6 (contains 7e8ffedd) passed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-c3: URL dedupe keys and display URLs drop explicit non-default ports (dead port_or_known_default comparison) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.1][1] | need bug report for port dedupe | 1 |
| read-by | [agent:bob-cli-an.6.6.6.5.6.5.5.6.6.land][2] | Confirm landing status | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.6.6.5.6.5.5.6.6.land.md

<!-- sase:referenced-by:end -->
