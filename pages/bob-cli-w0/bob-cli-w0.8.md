# Bead: bob-cli-w0.8 — Ref Card byline, generalized Listen chip, and Reading Board books

[Bead Pages](../README.md) / [bob-cli-w0](README.md) / bob-cli-w0.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.8k.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.8k.plan.md) · **Assignee:** `bob-cli-w0.8` · **Size:** medium
**Created:** 2026-12-08 11:49:59 EST · **Closed:** 2026-12-08 12:14:37 EST
**Plan:** [202612/audible\_books\_route.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/audible_books_route.md)

## Description

plugin_surfaces: in bob-plugins, extend the Ref Card byline with narrator and runtime and make Listen open an audio-primary source_url. Give the Reading Board a books kind, update the mounted ref-card docs, build, and run bob plugins sync.

## Notes

[2026-12-08T17:14:37Z · bob-cli-w0.8] plugin_surfaces: Ref Card byline adds narrator (read by the author / read by NAME) and a positive duration_minutes as '6 h 13 min'; Listen opens local audio: or else an audio-primary source_url (narrator: or Spotify episode) as a passive link; Reading Board KIND_MAP includes books (📕 Book). Updated mounted ref-card.md. Verified npm run build, npm run build:check, npm run test:unit (11759 pass / 0 fail), docs:inventory:check, and bob plugins sync. access_chip=pd_page so Listen uses source_url, not Cloud Player.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-w0.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.8/README.md) | [bob-cli-w0.8](bob-cli-w0.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@b034a10`](https://github.com/bobs-org/bob-plugins/commit/b034a109895dd3f08d338413094e0293d42a0266) | feat(ref-card): show narrator, runtime, and audio-primary Listen | [bob-cli-w0.8](bob-cli-w0.8.md) | 2026-12-08 12:16:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-w0.8][1] | Need the phase scope, design file, notes, and DECISIONS | 3 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-w0.8/README.md

<!-- sase:referenced-by:end -->
