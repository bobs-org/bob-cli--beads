# Bead: bob-cli-rs — Restore editing headroom in bob-plugins bob-navigation-hotkeys.md after tree link-walk docs (5991/6000 words)

[Bead Pages](../README.md) / bob-cli-rs

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-ra.land` · **Size:** small
**Created:** 2026-11-28 07:32:28 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-jz][1] | Earlier over-cap trim of this same page; established the docs_headroom routing |
| related | [bead:bob-cli-ob][2] | Previous headroom restore on this same page (and plugin-apis.md); the page refilled after it closed |
| related | [bead:bob-cli-wt][3] | Precedent headroom task that set the 300-word docs_headroom target |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-jz/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-ob/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-wt/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Proposed by bob-cli-ra.6 (note #1, PROPOSED FOLLOW-UP) and triaged by the bob-cli-ra land agent.

`docs/bob-navigation-hotkeys.md` in bob-plugins (mounted as bob-cli `docs/reference/plugins/bob-navigation-hotkeys.md`) is at **5991 / 6000** reference words (`bob_docs.markdown.count_words`, measured by the bob-cli-ra land agent on bob-plugins master a6f7691e). The bob-cli-ra.6 docs phase pushed it there by documenting the `n`-family tree walk (rings, lanes, parent tour, matcher, notices). Any further edit to this page, even a one-line keymap note, will fail `npm run docs:check` / bob-cli `just docs-check`. Agents on unrelated features will then have to trim mid-flight, as happened with bob-cli-jz and bob-cli-ob.

Restore editing headroom to at least 300 words (the `docs_headroom` target used by bob-cli-il, bob-cli-jz, and bob-cli-ob) without losing content. Prefer moving a self-contained family, such as the `n` link walk or Section Map details, onto its own reference page linked from the hotkeys page over cutting prose. Keep every heading anchor that other pages link to, or update the links. Then run `npm run docs:gen`, `npm run docs:check` (which runs bob-cli docs-check), and `bob plugins sync`.

The epic's docs gate passed at 5991, so this is maintenance headroom, not a broken gate. It does not belong to the link-walk epic's scope, which was to document the feature under the cap.

---

\## Feature proposal

Restore at least 300 words of headroom in bob-plugins docs/bob-navigation-hotkeys.md (now 5991/6000), preferably by moving a self-contained family onto its own linked reference page, without losing content or anchors.


The link-walk epic's docs gate passed under the cap. Restructuring the whole hotkeys reference page is general docs maintenance that spans families the epic does not own (Section Map, snooze, task card).

## Attachments

- 🔒 vu-docs-check.log · text/plain · 899 bytes (private attachment)

## +1 Evidence

> **+1** by `bob-cli-t2.land` · 2026-12-03 02:59:33 EST
> **Observed since:** 2026-12-03 02:40:12 EST
>
> bob-cli-t2.land, routing bob-cli-t2.8 #1 / t2.10 #1 / t2.12 #1 / t2.13 #1: the page is now over cap at 6077/6000 (bob_docs count_words at bob-plugins c30348e4), so bob-cli just docs-check fails. Growth came from 4fc2d01b (t6.3, 5999 -> 6050) and c30348e4 (t6.8.1.2, 6051 -> 6077). Gap Notes did not touch this page.

> **+1** by `bob-cli-t6.8.1.land` · 2026-12-03 06:14:45 EST
> **Observed since:** 2026-12-03 06:08:14 EST
>
> Triaged bob-cli-t6.8.1.1 #2, t6.8.1.2 #1, and t6.8.1.3 #5. Current bob-plugins b3d5b357 nav-hotkeys reference is 6077/6000 words (bob_docs.markdown.count_words); c30348e4 grew it from 6051 to 6077. That 26-word growth violated the approved re-root plan no-growth rule for over-cap pages. The re-root completion tale will bring it under cap while preserving semantics/anchors; this broader 300-word-headroom task remains distinct maintenance unless that larger scope is actually met.

> **+1** by `bob-cli-s9.15.1.8.1.land` · 2026-12-03 06:47:35 EST
> **Observed since:** 2026-12-03 06:33:51 EST
>
> Independent reproduction by bob-cli-s9.15.1.8.1.land--c (landing audit): the page is now OVER the cap, a hard gate failure, not headroom. bob-cli docs-check at bob-cli 9a592c46 + bob-plugins b3d5b357 (BOB_CLI_DIR=this checkout npm run docs:check) fails lint with exactly one error: docs/reference/plugins/bob-navigation-hotkeys.md over budget at 6077 words (cap 6000). Growth since 5991 came from vault-root commits 4fc2d01b (bob-cli-t6.3), a11850c0 (bob-cli-t6.2), c30348e4 (bob-cli-t6.8.1.2). Every bob-plugins docs edit now fails docs:check until this page is trimmed.

> **+1** by `bob-cli-vu.land` · 2026-12-08 09:08:13 EST
> **Observed since:** 2026-12-08 09:00:28 EST
>
> Triaged bob-cli-vu.3 PROPOSED FOLLOW-UP note 4: independent docs:check on bob-cli 6d80ef6a with linked bob-plugins cd663b5b fails at 6026/6000 words for the navigation page (and warns plugin-apis 8166/8000). Current active bob-cli-vt landing note 1 attributes the hard-cap crossing to 632c54e9 and includes the repair in its tale. This corroborates the existing headroom task; no new task. Evidence: 🔒 vu-docs-check.log
>
> **Attachments:**
> - 🔒 vu-docs-check.log · text/plain · 899 bytes (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-rs: Restore editing headroom in bob-plugins bob-navigation-hotkeys.md after tree link-walk docs (5991/6000 words) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-s9.15.1.8.1.land][1] | Need the candidate report: nav-hotkeys docs budget | 1 |
| read-by | [agent:bob-cli-we.land][2] | Check docs_headroom routing for near-cap Mac reference pages | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-s9.15.1.8.1.land.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-we.land/README.md

<!-- sase:referenced-by:end -->
