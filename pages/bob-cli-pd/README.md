# Bead: bob-cli-pd — Reuse a resolved Spotify short link's episode page in create and ingest instead of fetching it twice

[Bead Pages](../README.md) / bob-cli-pd

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-os.land` · **Size:** small
**Created:** 2026-11-22 04:06:59 EST

## Description

\## Feature proposal

Proposed by bob-cli-os.5 note #2 (PROPOSED FOLLOW-UP); triaged by the bob-cli-os land agent.

`spotify::resolve_short_link` already returns the downloaded final episode page (`ResolvedShortLink.body`), and `podcast::dossier::prepare` / `metadata::fetch_episode` already accept a `prefetched_page`. But both callers drop the body. `spotify::prepare_create_target` returns only the final URL, and its `ScratchDir` (holding the body) is dropped when it returns. `ingest.rs::spotify_ingest_url` does the same. Then `create/podcast_route.rs::prepare_dossier` and `ingest.rs::ingest_podcast_route` pass `None`. So every spotify.link / spoti.fi capture fetches the episode page twice.

Proposal: keep the short-link scratch alive and thread the body path through `CreateOptions` (create) and through the ingest route, so `prepare` reuses it. Reuse it only when the final status was 200 and the final URL parsed as the same episode. Add a fake-curl test that counts episode-page requests for a short link (one, not two) on both create and ingest.


The epic plan noted that episode_route could reuse the body, but the delivered behavior is correct either way: it costs one extra HTTP request per short link, with no wrong output. It is a small efficiency follow-up outside the landed epic's acceptance criteria.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-pd: Reuse a resolved Spotify short link's episode page in create and ingest instead of fetching it twice [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-os.land][1] | Confirm link and status writes after a timed-out batch | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-os.land/README.md

<!-- sase:referenced-by:end -->
