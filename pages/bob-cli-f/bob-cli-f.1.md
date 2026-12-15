# Bead: bob-cli-f.1 — Extract podcasts into per-show notes with a Bases dashboard

[Bead Pages](../README.md) / [bob-cli-f](README.md) / bob-cli-f.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tt](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.tt/README.md) · **Assignee:** `bob-cli-f.1` · **Size:** medium
**Created:** 2026-08-06 07:33:58 EDT · **Closed:** 2026-08-06 07:38:58 EDT
**Plan:** [plans:202608/modernize\_quote\_and\_podcasts.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202608/modernize_quote_and_podcasts.md)

## Description

podcasts: create the `[[podcast]]` type note, one `podcasts/<slug>.md` note for each of the 15 shows, a `podcasts.base` dashboard modeled on `eat.base`, and rewrite `podcasts.md` into a hub note that keeps all 17 legacy block anchors alive on its new lines.

## Notes

[2026-08-06T11:38:44Z · bob-cli-f.1] PROPOSED FOLLOW-UP: Retarget the 36 inbound [[podcasts#^z-...]] links across ~20 vault notes to [[podcasts/<slug>]] — the legacy anchors still resolve, but per-show links would be more readable now that the notes exist.

[2026-08-06T11:38:46Z · bob-cli-f.1] PROPOSED FOLLOW-UP: eat.base is not embedded anywhere in the vault — eat.md was never modernized the way podcasts.md now is, so the restaurant dashboard is only reachable by opening the .base file directly.

[2026-08-06T11:38:58Z · bob-cli-f.1] Created ~/bob/podcast.md type note, 15 podcasts/<slug>.md per-show notes, podcasts.base (4 views modeled on eat.base), and rewrote podcasts.md as a hub note; added [[podcasts]] to mind.md Related notes. Verified: all 17 original ^z- anchors present exactly once in the new podcasts.md and nowhere else outside verbatim ## Source fences (anchor set diffs identical against the pre-rewrite backup); all 18 backup URLs each land in exactly one new file, character-for-character including the long Spotify ?si= query strings; podcasts.base parses under yaml.safe_load with views [Subscribed, All Podcasts, Unsubscribed, Recently Added]; 'bob query' returns exactly the 15 notes matching FROM "podcasts" WHERE type = [[podcast]] (9 subscribed / 6 unsubscribed); frontmatter of all 17 new/changed notes parses with quoted-wikilink parent/type; every wikilink target in the new files resolves to an existing .md/.base; no zorg frontmatter, ID::/LID::, NNNNNN#XX prefixes or ====== banners remain in podcasts.md. Vault working tree shows only M mind.md, M podcasts.md, ?? podcast.md, ?? podcasts.base, ?? podcasts/ on top of the pre-existing baseline; nothing staged or committed.

## Dependencies

- **Blocks:** [bob-cli-f.3](bob-cli-f.3.md) ✓ · ⧖ 2026-08-06
