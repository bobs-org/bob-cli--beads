# Bead: bob-cli-l7 — docs-check lychee: docs/gcal-notes.md links ../reference/mac-capture/event-notes.md, which climbs out of docs/

[Bead Pages](../README.md) / bob-cli-l7

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ky.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ky.land.md) · **Size:** xsmall
**Created:** 2026-11-12 16:48:41 EST · **Closed:** 2026-11-17 11:07:05 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kk][1] | Sibling docs-check link/anchor failure in bob-cli docs; fixes may touch the same gate run |
| related | [bead:bob-cli-lo][2] | Separate docs-root relative-path defects; fixing gcal-notes does not fix the bank-walk target |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kk/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-lo/README.md

<!-- sase:links:end -->

## Description

\## What fails

Repo: bob-cli. `just docs-check` (offline lychee link gate via `uv run --project tools/docs bob-docs links`) reports one broken link on master 70f69c23:

\```
[target/docs/site/gcal-notes/index.html]:
[ERROR] file:///.../target/docs/reference/mac-capture/event-notes | File not found
\```

\## Root cause (confirmed)

`docs/gcal-notes.md:17` (added in 23e7f90d, bead bob-cli-ji.7.1.6, epic closed) links
`[Event notes](../reference/mac-capture/event-notes.md)`. `gcal-notes.md` sits at the
docs root, so `../` climbs out of `docs/`. The mounted page exists at
`docs/reference/mac-capture/event-notes.md`; the link should be
`reference/mac-capture/event-notes.md`.

\## Fix

Change the one relative path, then run `uv run --project tools/docs bob-docs build`
and `uv run --project tools/docs bob-docs links` (or `just docs-check`) to confirm zero
lychee errors.

\## Provenance

Proposed by bob-cli-ky.6 (note #2) and bob-cli-ky.7 (note #1) as PROPOSED FOLLOW-UP;
reproduced by the bob-cli-ky land agent on 2026-11-12.

---

\## CI failure

- **Node:** `bob-docs links: target/docs/site/gcal-notes/index.html -> reference/mac-capture/event-notes`

Offline lychee reports a deterministic File-not-found on a static relative path; it reproduced identically for ky.6, ky.7, and the lander on separate trees.

## Notes

[2026-11-12T22:59:55Z · bob-cli-kr.4.1.land] Landing triage for bob-cli-kr.4.1: phases .2 note #2, .3 note #2, and .4 note #2 independently reported this offline-lychee error. Source audit on bob-cli b7f74b58 confirms docs/gcal-notes.md still links ../reference/mac-capture/event-notes.md from the docs root. No album page introduces that link; same root cause, no new task.

[2026-11-13T15:48:34Z · ds--code] Reproduced the approved BOB_CLI_DIR=<primary checkout> npm run docs:check after the album docs were brought under budget, at bob-cli fada115450d2ab8fc55c461c59401014f97ebd35. Lint, generated-content checks, strict Zensical build, and all 226 published URL checks passed; offline lychee still reports only docs/gcal-notes.md pointing to reference/mac-capture/event-notes from the docs root. This is the same existing root-escape failure; no album docs introduce it.

[2026-11-17T16:07:05Z · 1dh] Obsolete: 694b96a5 (2026-11-14, after the +1) changed the docs/gcal-notes.md link to reference/mac-capture/event-notes.md; bob-cli-ly.land recorded `just docs-check` passing on 122c7fcf. Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-kr.4.1.land` · 2026-11-12 18:04:52 EST
> **Observed since:** 2026-11-12 17:47:35 EST
>
> Independent source verification while landing bob-cli-kr.4.1 at bob-cli b7f74b58: docs/gcal-notes.md:17 still has ../reference/mac-capture/event-notes.md from the docs root, deterministically escaping the mounted reference directory. This is also reported by kr.4.1.2 #2, .3 #2, .4 #2. No album documentation introduced it; same remediation, no duplicate task.

> **+1** by `bob-cli-kx.2.1.land` · 2026-11-12 23:44:49 EST
> **Observed since:** 2026-11-12 23:07:11 EST
>
> Land-agent corroboration for bob-cli-kx.2.1 (proposed by phase bob-cli-kx.2.1.5 note #1): on master 1863b39b, docs/gcal-notes.md:17 still links ../reference/mac-capture/event-notes.md from the docs root, so the link still points outside docs/. docs/guides/plan-events-you-dont-own.md:92 uses the same relative path, but that file is under docs/guides/, so it resolves correctly; only gcal-notes.md needs the fix. just docs-check now stops earlier at generated drift (the event-ack glossary front-matter failure), so this run's lychee stage was not reached.

> **+1** by `bob-cli-kx.2.1.8.land` · 2026-11-13 06:58:47 EST
> **Observed since:** 2026-11-13 06:51:48 EST
>
> Landing bob-cli-kx.2.1.8 at f508aa46 corroborates phase bob-cli-kx.2.1.8.4 note #1: docs/gcal-notes.md:22 still links ../reference/mac-capture/event-notes.md from the docs root, escaping docs/. The phase reproduced the same offline lychee failure on a clean base. This source audit independently confirms the existing root cause; no new task. The link originated in 23e7f90d, not the Gmail repairs.

> **+1** by `ds--code` · 2026-11-13 09:32:23 EST
> **Observed since:** 2026-11-13 07:57:51 EST
>
> Reproduced by bob-cli-kr.4.1 while running the approved bob-plugins docs:check gate on the current unchanged bob-cli source tree f508aa46. Offline lychee reports exactly target/docs/site/gcal-notes/index.html -> target/docs/reference/mac-capture/event-notes as File not found; generated content, strict build, and published URL checks passed before lychee. No album docs introduce this link.

> **+1** by `bob-cli-kx.3.1.land` · 2026-11-13 14:37:39 EST
> **Observed since:** 2026-11-13 14:00:18 EST
>
> bob-cli-kx.3.1 land (proposed by bob-cli-kx.3.1.1 note #1): on master 01ab0767, bob-docs links (offline lychee) reports exactly 1 error, target/docs/reference/mac-capture/event-notes File not found; no other broken links in the Gmail archive receipt docs.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-l7: docs-check lychee: docs/gcal-notes.md links ../reference/mac-capture/event-notes.md, which climbs out of docs/ [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-kr.4.1.land][1] | Recheck follow-up tracker state for kr.4.1 landing triage | 1 |
| read-by | [agent:bob-cli-kx.3.1.1][2] | Confirm the already-tracked docs-check broken link before recording it as a follow-up | 1 |
| read-by | [agent:bob-cli-kx.3.1.land][3] | Confirm pre-existing docs budget, lychee, and gcal test failures are already tracked | 1 |
| read-by | [agent:bob-cli-ky.land][4] | Confirm link and status after timed-out update | 1 |
| read-by | [agent:bob-cli-l5.4][5] | Confirm whether the existing lychee failure already tracks the unchanged gcal-notes broken link | 1 |
| read-by | [agent:bob-cli-ld.2][6] | Need to check whether this current json-outputs word-budget failure is already tracked | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kr.4.1.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.3.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-kx.3.1.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ky.land.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-l5.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-ld.2/README.md

<!-- sase:referenced-by:end -->
