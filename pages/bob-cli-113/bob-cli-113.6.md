# Bead: bob-cli-113.6 — Update refs.base and migrate the two 2026-12-18 Keep video shares

[Bead Pages](../README.md) / [bob-cli-113](README.md) / bob-cli-113.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.6` · **Size:** small
**Created:** 2026-12-19 06:52:26 EST · **Closed:** 2026-12-19 18:00:46 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

## Description

vault-refs-base-and-migration: add videos to ~/bob/refs.base and migrate CikQoscoTsQ and zASe_52Wtfw in the live vault without changing bob-cli source, so no bob-cli commit is expected.

## Notes

[2026-12-19T23:00:31Z · bob-cli-113.6] PROPOSED FOLLOW-UP: Raise YouTube shorts/watch HTML fetch caps — live /shorts HTML is ~1.2–2.3 MiB and /watch ~1.25 MiB, so SHORTS_BODY_MAX_BYTES=256KiB and PAGE_MAX_BYTES=1MiB fail-open; Credits to Gasisa AI Short Poster rendered 2 pages when the watch page was skipped, while This video hit me so hard rendered 1 page with ytInitialData.

[2026-12-19T23:00:38Z · bob-cli-113.6] PROPOSED FOLLOW-UP: Strip glued trailing hashtags in clean_video_title — oEmbed title "Goku vs one punch#shorts #shortvideo #goku #saitama" currently cleans to "Goku vs one punch#shorts" because punch#shorts is not a word-initial hashtag.

[2026-12-19T23:00:46Z · bob-cli-113.6] Updated ~/bob/refs.base with 🎬 Video category. Filed ref/videos/credits_to_gasisa_ai.md (ready, parent bob, duration_seconds 45, video_format short) and cancelled bob.md#^goku-vs-satima with superseded by [[bob#^ref-credits-to-gasisa-ai]], Keep 💡 preserved. Filed ref/videos/this_video_hit_me_so_hard.md (read, parent kelly, duration_seconds 42, video_format short) and wikilinked kelly.md#^grim-reaper-video req while leaving ^video-hit-me cancelled. Verified bob ref list -t videos, find youtube:CikQoscoTsQ and youtube:zASe_52Wtfw, and bob ref doctor result ok with video.json present. No --epic-symbol leftovers. No bob-cli source change.

## Dependencies

- **Depends on:** [bob-cli-113.4](bob-cli-113.4.md) ✓ · ⧖ 2026-12-19
- **Depends on:** [bob-cli-113.5](bob-cli-113.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.6/README.md) | [bob-cli-113.6](bob-cli-113.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-113.3][1] | Check phase 6 dependency tree | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md

<!-- sase:referenced-by:end -->
