# Bead: bob-cli-w0 — Audible books become first-class book references

[Bead Pages](../README.md) / bob-cli-w0

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.land`
**Created:** 2026-12-08 11:49:58 EST · **Closed:** 2026-12-08 21:03:05 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/audible_books_route.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md

<!-- sase:links:end -->

## Description

An Audible book link given to `bob ref create`, capture, or Keep files one deduplicated `books` reference. Its PDF is a quiet Book Dossier (cover, byline, narrator, runtime, a chapter table, and the publisher overview), and it gets one reading task. No browser, login, or DRM is involved. Every other Audible link, and every Amazon product page, is refused or kept as an ordinary item, with a hint that says what to do instead. Four Thousand Weeks is filed this week and upgraded to the dossier once the route lands. The Ref Card, Reading Board, Bob Refs, and refs.base present books properly.

## Notes

[2026-12-09T01:17:48Z · bob-cli-w0.land] Land triage of PROPOSED FOLLOW-UPs: (1) w0.6 #1 docs/reference/glossary.md #hide drift - declined, not caused by this epic and already resolved: bob-cli-w1's landing left no docs-gen drift and just docs-check passes on 2e4c932e (449 passed). (2) w0.6 #2 and w0.10 #3, the two capture_language record #hide test failures - declined as tasks, not caused by this epic; fixed by bob-cli-w1 landing commit 2e4c932e (capture_language::tests::record now 38 passed, 0 failed). (3) w0.10 #1, unify the audiobook renderer with the shared article_json contract and retire the live-path normalizer - this epic caused it (w0.4 built the renderer against a fixture that does not follow the contract), so it is folded into the landing tale, not filed as a task. The landing tale also covers verification gaps this epic caused: transient Audible fetch failures in capture/Keep jobs become permanent unsupported_content, -A is ignored by the dossier byline, the lowercase 'unabridged' format, the missing plan-required overrides test, route_hint lists in docs/capture.md and docs/ref-jobs.md that omit audiobook, and an incomplete non-goals list. The plan's Deferred follow-ups (clip import, Keep share unwrapping/a.co, bob audible library, Kindle, narrator/duration in ref list JSON) each wait on a reopen trigger, so none was filed.

[2026-12-09T02:03:05Z · bob-cli-w0.land] Landed. Verified all 10 phases against plan:202612/audible_books_route.md and its decisions (file_now=yes, edition=us, parent=gtd, access_chip=pd_page, search=yes). bob-cli commits c511f18f, cfc1218d, 191b8c49, e114e1b4, 8101ac93, 7e1de9f5, f13b8a9a; bob-plugins b034a109 (Ref Card narrator/runtime byline, audio-primary Listen, Reading Board books); bob-mac-capture f2e33148 (book thumbnail, orange tint, book/audiobook/audible words, Audiobook chip; exact-SHA macOS CI green). Vault: ref/books/four_thousand_weeks under gtd with narrator and duration_minutes 373 and a 2-page Book Dossier; refs.base /books branch; ^audible-ref req retitled, unchecked. Integration: post-start #hide, capture -y, and keep.indicator commits need no change; -U already refuses Audible targets. Landing fixes: transient Audible catalog/page failures stay retryable (http_status/network/timeout) instead of permanent unsupported_content; -A wins on the dossier byline; format title-cased; overrides-win CLI test added; renderer validates and lays out the shared audiobook contract natively (normalizer removed, Listen on Audible pill, BOOK n series kicker); docs list the audiobook route hint and every non-goal. Follow-ups: glossary drift and record #hide test failures declined (not epic-caused, fixed by bob-cli-w1 landing 2e4c932e); renderer-contract unification done here; plan Deferred follow-ups wait on their reopen triggers. Gates: just fmt, just check, just check-web-clip-adapter, and just docs-check passed. just symvision is not a recipe in bob-cli's justfile; sase bead epic-symbols bob-cli-w0 listed none and the working-tree whitelist is empty.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-w0.1](bob-cli-w0.1.md) | File Four Thousand Weeks today from authored Markdown | ✓ closed | small | 2026-12-08 | 1 | 0 |
| [bob-cli-w0.10](bob-cli-w0.10.md) | refs.base books branch, upgrade the filed book, and live smoke | ✓ closed | small | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.2](bob-cli-w0.2.md) | Audible link identity, canonical dedupe, and routing guards | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.3](bob-cli-w0.3.md) | Browserless catalog ladder, chapters, and cover | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.4](bob-cli-w0.4.md) | The audiobook Book Dossier layout in the offline renderer | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.5](bob-cli-w0.5.md) | The audiobook route in bob ref create | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.6](bob-cli-w0.6.md) | Capture jobs and Keep file Audible books through the same route | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.7](bob-cli-w0.7.md) | bob audible search for canonical book links | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.8](bob-cli-w0.8.md) | Ref Card byline, generalized Listen chip, and Reading Board books | ✓ closed | medium | 2026-12-08 | 1 | 1 |
| [bob-cli-w0.9](bob-cli-w0.9.md) | Bob Refs shows books with cover, tint, and search words | ✓ closed | small | 2026-12-08 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-w0: Audible books become first-class book references [closed]"]
    n1["bob-cli-w0.1: File Four Thousand Weeks today from authored Markdown [closed]"]
    n2["bob-cli-w0.10: refs.base books branch, upgrade the filed book, and live smoke [closed]"]
    n3["bob-cli-w0.2: Audible link identity, canonical dedupe, and routing guards [closed]"]
    n4["bob-cli-w0.3: Browserless catalog ladder, chapters, and cover [closed]"]
    n5["bob-cli-w0.4: The audiobook Book Dossier layout in the offline renderer [closed]"]
    n6["bob-cli-w0.5: The audiobook route in bob ref create [closed]"]
    n7["bob-cli-w0.6: Capture jobs and Keep file Audible books through the same route [closed]"]
    n8["bob-cli-w0.7: bob audible search for canonical book links [closed]"]
    n9["bob-cli-w0.8: Ref Card byline, generalized Listen chip, and Reading Board books [closed]"]
    n10["bob-cli-w0.9: Bob Refs shows books with cover, tint, and search words [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n1 -.-> n2
    n3 -.-> n4
    n4 -.-> n6
    n4 -.-> n8
    n5 -.-> n6
    n6 -.-> n7
    n7 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.1/README.md) | [bob-cli-w0.1](bob-cli-w0.1.md) | 0 |
| [bbugyi200.apollo.bob-cli-w0.10](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.10.md) | [bob-cli-w0.10](bob-cli-w0.10.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.2/README.md) | [bob-cli-w0.2](bob-cli-w0.2.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.3/README.md) | [bob-cli-w0.3](bob-cli-w0.3.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.4/README.md) | [bob-cli-w0.4](bob-cli-w0.4.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.5/README.md) | [bob-cli-w0.5](bob-cli-w0.5.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.6](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.6.md) | [bob-cli-w0.6](bob-cli-w0.6.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.7](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.7/README.md) | [bob-cli-w0.7](bob-cli-w0.7.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.8/README.md) | [bob-cli-w0.8](bob-cli-w0.8.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.9](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.9.md) | [bob-cli-w0.9](bob-cli-w0.9.md) | 1 |
| [bbugyi200.apollo.bob-cli-w0.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-w0.land.md) | [bob-cli-w0](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-mac-capture | [`bob-mac-capture@f2e3314`](https://github.com/bobs-org/bob-mac-capture/commit/f2e331482f0a721a5411338a2dca983f716572f9) | feat(refs): present audiobook books in Bob Refs | [bob-cli-w0.9](bob-cli-w0.9.md) | 2026-12-08 12:11:41 EST |
| bob-plugins | [`bob-plugins@b034a10`](https://github.com/bobs-org/bob-plugins/commit/b034a109895dd3f08d338413094e0293d42a0266) | feat(ref-card): show narrator, runtime, and audio-primary Listen | [bob-cli-w0.8](bob-cli-w0.8.md) | 2026-12-08 12:16:46 EST |
| bob-cli | [`c511f18`](https://github.com/bobs-org/bob-cli/commit/c511f18fba2d723b5d4188bb0c4620da10c5db15) | feat(web-clip): render audiobook book dossiers | [bob-cli-w0.4](bob-cli-w0.4.md) | 2026-12-08 12:17:57 EST |
| bob-cli | [`cfc1218`](https://github.com/bobs-org/bob-cli/commit/cfc1218dd06c346945f15dd8c537b6811b588cda) | feat(highlights): add Audible identity layer | [bob-cli-w0.2](bob-cli-w0.2.md) | 2026-12-08 13:17:58 EST |
| bob-cli | [`191b8c4`](https://github.com/bobs-org/bob-cli/commit/191b8c49448c4058b4240e55596573de6846ff51) | feat(highlights): add Audible book metadata ladder, chapters, and cover | [bob-cli-w0.3](bob-cli-w0.3.md) | 2026-12-08 14:58:39 EST |
| bob-cli | [`e114e1b`](https://github.com/bobs-org/bob-cli/commit/e114e1b48e29f427609a588fe5e3b3edc30789e4) | feat(ref)!: add Audible book create route | [bob-cli-w0.5](bob-cli-w0.5.md) | 2026-12-08 16:44:08 EST |
| bob-cli | [`8101ac9`](https://github.com/bobs-org/bob-cli/commit/8101ac93dbbf8af12df2f1e4110acbd6770a4247) | feat(highlights): add bob audible search for catalog book links | [bob-cli-w0.7](bob-cli-w0.7.md) | 2026-12-08 17:07:40 EST |
| bob-cli | [`7e1de9f`](https://github.com/bobs-org/bob-cli/commit/7e1de9f5f5bbe32b115d906d3ff32c88129888fb) | feat(ref)!: file Audible books from capture and Keep | [bob-cli-w0.6](bob-cli-w0.6.md) | 2026-12-08 18:32:33 EST |
| bob-cli | [`f13b8a9`](https://github.com/bobs-org/bob-cli/commit/f13b8a9af947f7bbc7293a8dbd557dca28114166) | fix(ref): accept live Audible article\_json in the book renderer | [bob-cli-w0.10](bob-cli-w0.10.md) | 2026-12-08 19:42:25 EST |
| bob-cli | [`4a1f724`](https://github.com/bobs-org/bob-cli/commit/4a1f72488d2199367bf65e5407aeaa796676a8d8) | fix(ref): keep Audible outages retryable and read the audiobook contract natively | [bob-cli-w0](README.md) | 2026-12-08 21:04:59 EST |
| bob-cli--plans | [`bob-cli--plans@f2a31d1`](https://github.com/bobs-org/bob-cli--plans/commit/f2a31d11684d518b6426fff24efbd5058f51fed0) | docs(plan): mark Audible books epic and landing tale done | [bob-cli-w0](README.md) | 2026-12-08 21:06:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.2][1] | Need epic scope for audible_identity phase | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.2/README.md

<!-- sase:referenced-by:end -->
