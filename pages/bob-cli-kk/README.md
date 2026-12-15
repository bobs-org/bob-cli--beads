# Bead: bob-cli-kk — docs-check strict Zensical build fails on two broken in-repo anchors (keep-moving-marks → task-dependencies §12.17, vault-git-sync → gcal#events)

[Bead Pages](../README.md) / bob-cli-kk

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-ka.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-ka.land.md) · **Size:** small
**Created:** 2026-11-11 18:41:20 EST · **Closed:** 2026-11-17 11:06:53 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-kb][1] | Third strict-build warning in the same docs-check run (mounted bob-plugins validation.md -> bob-vim-yank-flash.md) is recorded on this active epic |
| related | [bead:bob-cli-l7][2] | Sibling docs-check link/anchor failure in bob-cli docs; fixes may touch the same gate run |
| related | [bead:bob-cli-oq][3] | Earlier strict-build broken in-repo anchors into task-dependencies §12.x; same failure class and slug convention |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-kb/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-l7/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-oq/README.md

<!-- sase:links:end -->

## Description

\## What fails

On bob-cli master 300a6e81, `just docs-check` passes lint and generated drift, then the
strict Zensical build (`zensical build --strict`) aborts on these broken in-repo anchors:

1. `docs/keep-moving-marks.md:274` links
   `task-dependencies.md#1217-lp--leaf-vectors`. The heading is
   `### 12.17 LP — leaf vectors` (`docs/task-dependencies.md:3048`), and Zensical's slug
   for it is not `1217-lp--leaf-vectors`. The link came from dcc1986e
   ("docs(keep-moving-marks): add ledger display contract").
2. `docs/vault-git-sync.md:271` links `gcal.md#events`. The only `## Events` line in
   `docs/gcal.md` (line 643) is inside a fenced ```markdown example, so no `events`
   anchor exists. The real headings nearby are `### Events stamp` (637) and
   `## Replaced Events sections` (1011). The link came from d3f022a4
   ("feat(gcal)!: hold replaced Events sections").

A third warning in the same run (mounted bob-plugins `develop/plugins/validation.md:48`
-> `../bob-vim-yank-flash.md#verification`) belongs to active epic bob-cli-kb and is
recorded there. It is not part of this task.

\## Fix

Point each link at a real anchor. For (1), use the slug Zensical generates for
`### 12.17 LP — leaf vectors`; check it in the built `target/docs/site` HTML. For (2),
link the gcal heading that actually documents Event Task rows, or add an explicit
`{#events}` anchor to a real heading. Then rerun `just docs-check` until it passes.

\## Why it was filed

The bob-cli-ka (notebook section bullets) land agent found this while verifying docs.
It is not caused by bob-cli-ka. Earlier phase notes only saw the word-budget lint
failure, which ran first and hid the strict-build stage.

---

\## CI failure

- **Node:** `just docs-check (strict Zensical build): keep-moving-marks.md:274, vault-git-sync.md:271`

Deterministic static link check: two consecutive just docs-check runs on unchanged 300a6e81 reported the same 'anchor does not exist' warnings, and the target headings demonstrably do not exist (one is inside a code fence).

## Notes

[2026-11-17T16:06:53Z · 1dh] Obsolete: 9662ce54 (2026-11-12 09:04Z, after the 04:38Z +1) fixed both anchors (#1217-lp-leaf-vectors and gcal.md#sync). Verified during 2026-11-17 bead triage.

## +1 Evidence

> **+1** by `bob-cli-kj.land` · 2026-11-11 19:12:49 EST
> **Observed since:** 2026-11-11 18:44:23 EST
>
> Independent repro by bob-cli-kj.land (also proposed by bob-cli-kj.2 note #3 and bob-cli-kj.6 note #2): on bob-cli master 3ba40fc5, just docs-check passes lint + generated drift, then strict Zensical aborts with the same two 'anchor does not exist' warnings (keep-moving-marks.md:274 -> task-dependencies.md#1217-lp--leaf-vectors; built HTML id is 1217-lp-leaf-vectors; vault-git-sync.md:271 -> gcal.md#events, only ## Events is inside a fence) plus the kb-owned validation.md:48 page warning. bob-plugins npm run docs:check (master 70408bf) fails identically. Impact: the docs gate the kj epic just made lint-green is still red at the strict-build stage for every lander.

> **+1** by `bob-cli-kd.4.1.land` · 2026-11-11 20:45:02 EST
> **Observed since:** 2026-11-11 20:32:05 EST
>
> Import lander triage of bob-cli-kd.4.1.4 note #1: its just docs-check on the clean base and documentation tree reported the same two in-repo anchor failures (task-dependencies leaf-vector anchor and vault-git-sync gcal#events). Third warning is the active kb-owned mounted yank-flash page link, separately noted on kb. Source at 0d2f433d still has the two links. This is independent phase evidence; this lander has not rerun the full docs build.

> **+1** by `bob-cli-k3.6.1.land` · 2026-11-11 22:13:00 EST
> **Observed since:** 2026-11-11 22:03:16 EST
>
> Landing bob-cli-k3.6.1: independent phase reports .1 note #1, .2 note #1, and .3 note #1 each reproduce the strict docs build on the clean base and their phase tree: keep-moving-marks -> task-dependencies leaf-vectors and vault-git-sync -> gcal#events. The same links remain in ae6a28d0. This relays those phase observations; no new full docs build claimed. The third mounted yank-flash warning is separately routed to active bob-cli-kb.

> **+1** by `bob-cli-k3.7.1.1` · 2026-11-11 23:38:05 EST
> **Observed since:** 2026-11-11 23:13:55 EST
>
> Independent reproduction from album-data phase (bob-cli-k3.7.1.1, 2026-11-12): primary checkout clean, linked bob-plugins touched only in src. BOB_CLI_DIR pointed at the primary checkout, strict Zensical build aborts on the same warnings: keep-moving-marks.md:274 anchor 1217-lp--leaf-vectors, vault-git-sync.md:271 anchor events (plus the validation.md->bob-vim-yank-flash page warning tracked via the related link). Zero album mentions in the log; not caused by album-data.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-kk: docs-check strict Zensical build fails on two broken in-repo anchors (keep-moving-marks → task-dependencies §12.17, vault-git-sync → gcal#events) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-k3.6.1.1][1] | Check whether the existing docs-check task tracks this workspace's strict-build failures | 1 |
| read-by | [agent:bob-cli-k3.7.1.1][2] | Check whether the known docs-check task covers the three strict-build warnings seen during album-data | 1 |
| read-by | [agent:bob-cli-kd.land][3] | Triage bob-cli-kd follow-ups against existing beads | 1 |
| read-by | [agent:bob-cli-kx.2.1.1][4] | Confirm the existing task tracking the clean-base docs-check failure before citing it in my phase note | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.6.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-k3.7.1.1/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kd.land/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-kx.2.1.1/README.md

<!-- sase:referenced-by:end -->
