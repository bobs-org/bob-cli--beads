# Bead: bob-cli-113 — YouTube Video References (ref\_type videos)

[Bead Pages](../README.md) / bob-cli-113

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9t.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9t.plan.md) · **Assignee:** `bob-cli-113.land`
**Created:** 2026-12-19 06:52:24 EST · **Closed:** 2026-12-19 21:00:23 EST
**Plan:** [202612/youtube\_ref\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/youtube_ref_notes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/youtube_ref_notes.md

<!-- sase:links:end -->

## Description

Support YouTube single-video links as first-class, PDF-backed ref_type: videos dossiers across bob-cli, Google Keep sync, Obsidian Ref Card / Reading Board, Bob Mac Capture / Bob Refs, and migrate the two 2026-12-18 Keep video shares.

## Notes

[2026-12-19T14:47:29Z · bob-cli-112.land] DISCOVERED ISSUE: Triaged from bob-cli-112.4 (note #2): src/native/config/mod.rs:433 (BOB_YOUTUBE_API_KEY, landed in e4d35479 for bob-cli-113.1) causes bob-docs lint and tools/docs/tests/test_lint.py (test_real_site_passes_lint, test_contract_grammar_examples_survive) to fail until documented or excepted (e.g., in bob-cli-113.3).

[2026-12-19T16:55:56Z · bob-cli-112.land--code] DISCOVERED ISSUE: During bob-cli-112 landing verification on 2026-12-19, `just check` exits 101 in its strict Clippy stage. Reproducing the justfile Clippy flags for `bob-obsidian` reports `clippy::collapsible_if` at `src/native/highlights_ref/youtube.rs:339-343`, in the YouTube timestamp parser added by this epic; the plain `cargo check -p bob-obsidian --all-targets --all-features` passes. bob-cli-112 did not modify the primary bob-cli tree. This epic owns the parser lint follow-up.

[2026-12-19T18:47:09Z · sase-20v.1.land] DISCOVERED ISSUE: Corroborated from epic sase-20v.1 phase sase-20v.1.1 (note #1, clean-base ToolRuns 3e45cae137b166535af619a0de098ffc and ce6a76596e884ff6bdbe5f606d034af1): src/native/config/mod.rs:433 (BOB_YOUTUBE_API_KEY) and the YouTube timestamp collapsible_if clippy failure were introduced by bob-cli-113.1 (e4d35479). Independently reproduced just docs-check failing on BOB_YOUTUBE_API_KEY on bob-cli@ae07da57.

[2026-12-19T23:13:28Z · bob-cli-113.land] LAND AUDIT & FOLLOW-UP TRIAGE (bob-cli-113.land): Verified bob-cli-113, all 6 children (.1-.6), commits (bob-cli e4d35479/ae07da57/b6e0dd7c; bob-plugins 76ba357e synced to ~/bob; bob-mac-capture 7157796c/44d257aa green CI run 50546498675), DECISIONS (zero_config, file_task, exclude_music, show_in_all, bob_and_read), bob-cli-113.6 expect_commit:false live vault migration, epic notes #1-#3 (BOB_YOUTUBE_API_KEY documented and passing bob-docs lint; youtube clippy::collapsible_if resolved), and post-start commits across all 3 repos. Follow-up triage: (1) bob-cli-113.3 #1 completion::kinds for agents requests:expect/image-index — declined (not epic-caused; already fixed in bob-cli 8dd9c34d); (2) bob-cli-113.3 #2 & bob-cli-113.4 #4 bob-snippets.md nav error / pre-existing plugin-apis.md budget warning — declined (not epic-caused; bob-snippets nav fixed in bob-plugins 9c9f9a50, verified bob-docs lint green; plugin-apis.md warning already tracked by bob-cli-zb); (3) bob-cli-113.4 #5 api.taskLinks p95 flake — corroborated +1 on bob-cli-pg (+8); (4) bob-cli-113.5 #1 BobProcessClientTests macOS CI flake — corroborated +1 on bob-cli-v4 (+4); (5) bob-cli-113.5 #2 docs/develop/decisions.md drift — declined (not epic-caused; already fixed in bob-cli 8dd9c34d, verified bob-docs generated-drift green); (6) bob-cli-113.6 #1 (live /shorts ~1.17-2.29 MiB and /watch ~1.25-1.60 MiB exceeding 256KiB/1MiB caps + 2-page Credits to Gasisa AI Short Poster) and (7) bob-cli-113.6 #2 (glued trailing hashtag punch#shorts surviving clean_video_title) — absorbed as epic-caused remaining work. Direct code & live YouTube verification also found: probe_shorts follows HTTP 303 redirects via fetch_url_capped (misclassifying standard videos as Shorts), metadata endpoints lack same-host redirect guard, InputForm::Short is unused fallback, chapters_from_initial_data misses real markersMap/chapterRenderer/timeRangeStartMillis and byte-slices UTF-8 unsafely, _youtube_chapter_list calls format_chapter_duration(None), reader.css has no .youtube-* styles (causing portrait Short posters to overflow to 2 pages), and bob ref list -f json omits video_format needed by bob-plugins Reading Board Short badges. Proposing lander-authored tale sase_plan_youtube_ref_landing_fixes.md to fix these defects, re-render both migrated live Shorts on 1 page, and close out bob-cli-113 (sase bead epic-symbols bob-cli-113 is empty).

[2026-12-20T02:00:23Z · bob-cli-113.land--code] Implemented youtube_ref_landing_fixes: non-redirecting Shorts probe with same-host guard and 5MiB caps, InputForm::Short fallback, real markersMap chapters/date/channel/description parsing with watch-HTML lengthSeconds fallback, glued hashtag stripping, YouTube dossier CSS with 1-page Short posters and real chapter segment durations, video_format in ref list JSON; re-rendered both live Shorts to 1 page (credits_to_gasisa_ai yt_initial_data @dagr8vireactz 2026-12-17 45s, this_video_hit_me_so_hard 1 page read/kelly); just lint/docs-check/web-clip-adapter green, youtube/fetch/video_format lib tests green, epic-symbols empty

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-113.1](bob-cli-113.1.md) | YouTube URL grammar, policy, identity, and capture lane | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.2](bob-cli-113.2.md) | Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.3](bob-cli-113.3.md) | Ref create, background ingest, Google Keep verification, and docs | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.4](bob-cli-113.4.md) | Obsidian videos Ref Card, Reading Board, and Copy Moment modal | ✓ closed | medium | 2026-12-19 | 1 | 1 |
| [bob-cli-113.5](bob-cli-113.5.md) | Bob Mac Capture preview fix and Bob Refs video support | ✓ closed | medium | 2026-12-19 | 1 | 2 |
| [bob-cli-113.6](bob-cli-113.6.md) | Update refs.base and migrate the two 2026-12-18 Keep video shares | ✓ closed | small | 2026-12-19 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-113: YouTube Video References (ref_type videos) [closed]"]
    n1["bob-cli-113.1: YouTube URL grammar, policy, identity, and capture lane [closed]"]
    n2["bob-cli-113.2: Bot-gate-resilient metadata ladder, PDF dossiers, and video.json store [closed]"]
    n3["bob-cli-113.3: Ref create, background ingest, Google Keep verification, and docs [closed]"]
    n4["bob-cli-113.4: Obsidian videos Ref Card, Reading Board, and Copy Moment modal [closed]"]
    n5["bob-cli-113.5: Bob Mac Capture preview fix and Bob Refs video support [closed]"]
    n6["bob-cli-113.6: Update refs.base and migrate the two 2026-12-18 Keep video shares [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n6
    n5 -.-> n6
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-113.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.1/README.md) | [bob-cli-113.1](bob-cli-113.1.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.2/README.md) | [bob-cli-113.2](bob-cli-113.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md) | [bob-cli-113.3](bob-cli-113.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.4/README.md) | [bob-cli-113.4](bob-cli-113.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-113.5](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-113.5.md) | [bob-cli-113.5](bob-cli-113.5.md) | 2 |
| [bbugyi200.apollo.bob-cli-113.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.6/README.md) | [bob-cli-113.6](bob-cli-113.6.md) | 0 |
| [bbugyi200.apollo.bob-cli-113.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-113.land.md) | [bob-cli-113](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`e4d3547`](https://github.com/bobs-org/bob-cli/commit/e4d354796b38b175083ace460d6aaa037811611f) | feat!: add YouTube URL identity and capture routing | [bob-cli-113.1](bob-cli-113.1.md) | 2026-12-19 08:38:07 EST |
| bob-cli | [`ae07da5`](https://github.com/bobs-org/bob-cli/commit/ae07da57b8cc55ef2c62b17c357792d6b51b2c6a) | feat(youtube): bot-gate-resilient metadata ladder, PDF dossiers, and video.json store | [bob-cli-113.2](bob-cli-113.2.md) | 2026-12-19 10:33:38 EST |
| bob-cli | [`b6e0dd7`](https://github.com/bobs-org/bob-cli/commit/b6e0dd7ca2c99cdc31a6f03a73e566ec6eee27ce) | feat!: add YouTube ref create, ingest, gkeep verification, and docs | [bob-cli-113.3](bob-cli-113.3.md) | 2026-12-19 14:37:37 EST |
| bob-plugins | [`bob-plugins@76ba357`](https://github.com/bobs-org/bob-plugins/commit/76ba357e09a85aa2eb6a3abcd4a7572c78342bd7) | feat(bob-ledger-tools): add videos Ref Card, Watch chips, and Copy Moment | [bob-cli-113.4](bob-cli-113.4.md) | 2026-12-19 15:17:31 EST |
| bob-mac-capture | [`bob-mac-capture@7157796`](https://github.com/bobs-org/bob-mac-capture/commit/7157796c49fa76f8abb343b7651668f99211f2bf) | feat(refs): video references with Shift-Return watch and Copy Moment | [bob-cli-113.5](bob-cli-113.5.md) | 2026-12-19 15:53:51 EST |
| bob-mac-capture | [`bob-mac-capture@44d257a`](https://github.com/bobs-org/bob-mac-capture/commit/44d257aae3c8770a9ae4bc04f735034e044b6443) | fix(refs): support Cmd-V paste in Copy Moment and add video UI tests | [bob-cli-113.5](bob-cli-113.5.md) | 2026-12-19 17:14:03 EST |
| bob-cli | [`fd2daf4`](https://github.com/bobs-org/bob-cli/commit/fd2daf4fed8e66a8d64b20ea02dadd527b932957) | fix(youtube): landing repairs for Shorts probe, chapters, hashtags, poster CSS, video\_format | [bob-cli-113](README.md) | 2026-12-19 21:02:08 EST |
| bob-cli--plans | [`bob-cli--plans@aacd347`](https://github.com/bobs-org/bob-cli--plans/commit/aacd3472998201110b74358c98facdb2d1969255) | docs(plans): mark youtube\_ref\_notes and landing fixes done for bob-cli-113 | [bob-cli-113](README.md) | 2026-12-19 21:02:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-112.land--code][1] | Verify the strict Clippy discovery note was recorded on its owning active epic. | 2 |
| read-by | [agent:bob-cli-113.3][2] | Check notes on parent epic bob-cli-113 | 4 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-112.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-113.3/README.md

<!-- sase:referenced-by:end -->
