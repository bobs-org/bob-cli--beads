# Bead: bob-cli-4v — Highlights URL validation accepts IPv4-mapped IPv6 literals for private hosts

[Bead Pages](../README.md) / bob-cli-4v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-4s.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-4s.land.md) · **Size:** small
**Created:** 2026-10-06 19:15:57 EDT · **Closed:** 2026-10-07 12:16:25 EDT

## Description

\## Bug

- **Location:** `src/native/highlights_ref/clip_url.rs::is_non_global_literal (via reject_private_host / validate_and_clean)`

Build bob from master fe1c05f. Use a scratch vault and a curl stub that always fails, so nothing is fetched:

    V=$(mktemp -d); mkdir -p $V/lib $V/ref $V/xlib
    BOB_HIGHLIGHTS_CURL=/bin/false bob highlights create 'http://127.0.0.1/x.pdf' -d -b $V
    #  -> error: private IP literal is not captured: "127.0.0.1"   (correct)
    BOB_HIGHLIGHTS_CURL=/bin/false bob highlights create 'http://[::ffff:127.0.0.1]/x.pdf' -d -b $V
    #  -> error: curl failed (exit 1) for http://[::ffff:7f00:1]/x.pdf   (validation passed; curl was invoked)
    BOB_HIGHLIGHTS_CURL=/bin/false bob highlights create 'http://[::ffff:10.0.0.1]/x.pdf' -d -b $V
    #  -> error: curl failed (exit 1) for http://[::ffff:a00:1]/x.pdf

Root cause: `is_non_global_literal` in `src/native/highlights_ref/clip_url.rs` (introduced in 44bfe589) checks IPv6 literals with `is_loopback`, `is_unspecified`, link-local and unique-local only. Rust's `Ipv6Addr::is_loopback` matches only `::1`, so an IPv4-mapped literal (`::ffff:a.b.c.d`) that embeds a loopback, RFC 1918, link-local or CGNAT/Tailscale IPv4 address passes. The fix is to map the address with `Ipv6Addr::to_ipv4_mapped()` (and consider the deprecated IPv4-compatible `::a.b.c.d` form and NAT64 `64:ff9b::/96`), apply the IPv4 rules to the embedded address, and add `validate_and_clean` unit tests for each form.

Separate design gap, out of scope for this fix: only the hostname string is checked, so a public DNS name that resolves to a private address is not blocked. Pinning the resolved address (for example curl `--resolve`) would also have to cover the clip adapter's browser navigation.


`validate_and_clean` gates every URL that `bob highlights clip` and `bob highlights create` capture. It also checks every redirect hop that the new curl fetcher (`fetch.rs`, epic bob-cli-4s) follows. The private-host rule is a documented contract ("public http(s) only, no userinfo, no private hosts"). An IPv4-mapped literal bypasses it, either typed directly or returned in a redirect `Location`, so bob can be pointed at loopback or LAN/Tailnet services. Exposure is low because Bryan chooses the URLs, but the contract is silently wrong.

## Notes

[2026-10-07T16:16:25Z · bob-cli-52.land] Resolved by bob-cli-52.2 (commit 3232214; RESOLVES note #4), verified by bob-cli-52.land on master 2d568fa: clip_url::is_non_global_literal now judges IPv4-mapped (::ffff:a.b.c.d) and IPv4-compatible (::a.b.c.d) IPv6 literals by their embedded IPv4 address. Unit cases cover [::ffff:127.0.0.1] and [::ffff:10.0.0.1] (clip_url.rs:427-428), and a CLI test with BOB_HIGHLIGHTS_CURL=/bin/false covers the same literals (tests/cli/highlights/create.rs:1590); both pass in the landing run. The separate design gap (a DNS name resolving to a private address) is closed by the same phase's per-hop resolved-address check with curl --resolve pinning. The NAT64 64:ff9b::/96 form is still not special-cased; that prefix is unroutable without a NAT64 gateway, so it is left as is.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4v: Highlights URL validation accepts IPv4-mapped IPv6 literals for private hosts [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.0e.cdx][1] | Independently audit every task created or +1ed in the fixed 48-hour window and rank impact for the cdx report | 1 |
| read-by | [agent:research.0e.cld][2] | Audit task beads created or +1ed in the last 48h to rank by impact | 1 |
| read-by | [agent:research.0e.mus][3] | research audit for impact ranking | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.cld/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.0e.mus/README.md

<!-- sase:referenced-by:end -->
