# Bead: bob-cli-w0.2 — Audible link identity, canonical dedupe, and routing guards

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.2` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 13:16:22 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

audible_identity: add the pure audible.rs marketplace and ASIN grammar. It gives canonical /pd/<ASIN> identity and dedupe, audible: find keys, and RouteHint::Audiobook with capture/Keep admission. Non-book Audible paths, Amazon product pages, -L, -H, and collections are refused with teaching hints.

## Notes

[2026-12-08T18:15:58Z · bob-cli-w0.2] Bench capture-parse before/after on apollo (20 measured runs, 1 warmup, debug binaries, no vault): audible draft "read this https://www.audible.com/pd/Four-Thousand-Weeks/1250834384?source_code=x later" p50 before=47.34ms after=47.92ms (+1.2%); plain article draft p50 before=46.18ms after=46.65ms (+1.0%). Audible-specific delta ~0.2%, far under the 20% lane gate. Startup dominates both; no regression.

[2026-12-08T18:16:22Z · bob-cli-w0.2] audible_identity landed: pure audible.rs (11 marketplaces, ASIN grammar, canonical /pd/<ASIN> identity+dedupe), audible: find keys with marketplace expansion, RouteHint::Audiobook with capture/Keep admission, teaching refusals for non-book/Audible/Amazon/-L/-H/collection. Verified: 11 lib audible tests, 3 CLI audible tests, full lib suite 9196 passed, cli create 157 + ingest 10 + spotify/url_routing 12 passed, fmt+clippy+docs-gen+docs-check clean, capture-parse bench +1.2% audible/+1.0% article (gate 20%). No PROPOSED FOLLOW-UPs.

## Dependencies

- **Blocks:** [bob-cli-w0.3](bob-cli-w0.3.md) ✓ · ⧖ 2026-12-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.2/README.md) | [bob-cli-w0.2](bob-cli-w0.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`cfc1218`](https://github.com/bobs-org/bob-cli/commit/cfc1218dd06c346945f15dd8c537b6811b588cda) | feat(highlights): add Audible identity layer | [bob-cli-w0.2](bob-cli-w0.2.md) | 2026-12-08 13:17:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.2][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.2/README.md

<!-- sase:referenced-by:end -->
