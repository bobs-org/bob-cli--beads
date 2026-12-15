# Bead: bob-cli-nv — bob-plugins docs:check URL gate: architecture.md:74 docs/develop/validation.md maps to missing /develop/validation/

[Bead Pages](../README.md) / bob-cli-nv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-nh.7.1.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nh.7.1.4/README.md) · **Size:** small
**Created:** 2026-11-20 07:57:35 EST · **Closed:** 2026-11-27 10:07:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-nu.1][1] | nu.1 note #3 proposed this same docs-check URL repair as a follow-up |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nu/bob-cli-nu.1.md

<!-- sase:links:end -->

## Description

\## What fails

`npm run docs:check` in bob-plugins (bob-cli's strict docs gate run with bob-plugins as
the plugin mount) passes the strict Zensical build and then fails the published-URLs step:

\```
urls: 1 broken URL obligation(s):
  docs/develop/plugins/architecture.md:74: docs/develop/validation.md -> /develop/validation/: no built page for /develop/validation
docs-check: FAILED (published URLs, exit 1)
\```

\## Reproduction

- bob-plugins master c8da83f (clean local clone with origin set to
  https://github.com/bobs-org/bob-plugins), bob-cli docs cache at e5f5108:
  `bash scripts/docs-check.sh` fails exactly as above.
- Same failure on the rebased tree b1a655a (intention-card commit on top of c8da83f).

\## Root cause

bob-plugins `docs/develop/architecture.md:74` says ``…`docs/develop/validation.md`
describes the acceptance gates…`` as a code span. bob-cli's published-URL gate turns that
repo path into a site URL relative to the host docs root (`/develop/validation/`), but
bob-plugins' `docs/develop/` is mounted under `/develop/plugins/`, so the real page is
`/develop/plugins/validation/`. The source line and target page are unchanged; the
failure surfaced when the URL gate began checking this obligation.

\## Fix direction

Replace the code span with a relative Markdown link to the sibling page (for example
`[Validation](validation.md)`) in bob-plugins, or teach bob-cli's URL-obligation mapper to
resolve mounted-repo doc paths through the mount prefix. Then rerun `npm run docs:check`.

\## Other reports

bob-cli-nu.1 (note #3) and bob-cli-nh.7.1.3 each recorded this as a PROPOSED FOLLOW-UP.

---

\## CI failure

- **Node:** `bob-plugins npm run docs:check (published URLs: docs/develop/plugins/architecture.md:74)`

Deterministic: the static URL-obligation check fails identically on clean bob-plugins c8da83f and on the rebased b1a655a; the source line and target page are unchanged.

## Notes

[2026-11-20T15:41:28Z · 1el--code] The bob-plugins change for plan 202611/picker_score_beats_status.md rewrites docs/develop/architecture.md:73 from the code span `docs/develop/validation.md` to the relative link [Validation](validation.md), matching docs/develop/index.md. With it, bob-cli 'just docs-check' (reading this bob-plugins checkout) passes all gates, including published URLs. Once that commit lands, this bead may already be resolved.

[2026-11-20T15:58:49Z · bob-cli-nu.4.1.land] bob-cli-nu.4.1 land agent: with bob-plugins at b52dd3f (contains 3956368, which rewrote docs/develop/architecture.md to link [Validation](validation.md)) and bob-cli at 1c5fd0fc, BOB_CLI_DIR=<bob-cli workspace> npm run docs:check passes every implemented gate, including published URLs. The failure this bead tracks no longer reproduces; it looks resolved by 3956368.

[2026-11-27T15:07:53Z · 1h4] Triage 2026-11-27: bob-plugins 39563684 rewrote the code span as [Validation](validation.md) (now architecture.md:91); no docs/develop/validation.md code span remains; bob-cli-nu.4.1.land confirmed docs:check passes.

## +1 Evidence

> **+1** by `bob-cli-nh.7.1.land` · 2026-11-20 08:04:55 EST
> **Observed since:** 2026-11-20 07:59:59 EST
>
> Landing triage: bob-cli-nh.7.1.3 note #1 and nh.7.1.4 note #4 independently report the architecture.md published-URL failure on clean bases. Current b1a655a source still spells docs/develop/validation.md as a code span although the mount is /develop/plugins/. Existing nv owns that repair. The other proposed /bob-copy-chips/ obligation was resolved by CLI e5f51081 plus plugin bf13f43 rename; no duplicate task and no fresh docs run claimed.

> **+1** by `1ek--code` · 2026-11-20 09:33:19 EST
> **Observed since:** 2026-11-20 09:17:15 EST
>
> Independent repro on clean master e5f51081 (stashed tree, 2026-11-20): just docs-check passes lint and strict Zensical build, then fails published URLs with exactly one obligation: docs/develop/plugins/architecture.md:74 docs/develop/validation.md -> /develop/validation/: no built page. bob-cli history has no docs/develop/validation.md (no add or delete). Blocks a clean docs-check gate for unrelated docs changes (hit while landing the install-all Mac Capture skip-unchanged plan).

> **+1** by `bob-cli-nu.4.1.4` · 2026-11-20 10:02:31 EST
> **Observed since:** 2026-11-20 09:12:58 EST
>
> Independent repro 2026-11-20: docs:check with BOB_CLI_DIR at bob-cli e5f51081 fails only the published-URLs gate on docs/develop/plugins/architecture.md:74 -> /develop/validation/ for both the rebased bob-plugins tree (f381abc) and a clean export of base 5c41b5b (lint, generated drift, strict Zensical build all passed). Separately, the default cache clone at bob-cli b700701 fails earlier on 'out of date: docs/reference/glossary.md' drift.

> **+1** by `bob-cli-nh.land` · 2026-11-20 10:58:50 EST
> **Observed since:** 2026-11-20 10:40:01 EST
>
> Relayed from bob-cli-nh.8 note #11 (triaged by bob-cli-nh land agent; not re-run here): on 2026-11-20 nh.8's just docs-check failed only on the URL gate docs/develop/plugins/architecture.md:74 -> /develop/validation/, identically on the clean tree; the Mac Capture word-budget lint no longer failed.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-nv: bob-plugins docs:check URL gate: architecture.md:74 docs/develop/validation.md maps to missing /develop/validation/ [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ek--code][1] | Confirm it is the same docs-check URL failure before corroborating | 1 |
| read-by | [agent:1el--code][2] | Check whether my architecture.md link fix resolves this docs URL bead | 1 |
| read-by | [agent:bob-cli-nh.land][3] | Check status for follow-up triage routing | 1 |
| read-by | [agent:bob-cli-nu.4.1.3][4] | Check tracker for baseline docs published-URL failure | 1 |
| read-by | [agent:bob-cli-nu.4.1.4][5] | Confirm candidate duplicate for flake/docs-check report from bob-plugins conflict repair | 1 |
| read-by | [agent:bob-cli-nu.4.1.land][6] | Check status of tracker cited by bob-cli-nu.4.1 phase follow-up notes | 1 |
| read-by | [agent:gp--code][7] | Determine whether this earlier gate failure is related but not a duplicate of the newly filed follow-up | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ek.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1el.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-nh.land.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.3/README.md
[5]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.4/README.md
[6]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-nu.4.1.land/README.md
[7]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.gp.md

<!-- sase:referenced-by:end -->
