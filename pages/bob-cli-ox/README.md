# Bead: bob-cli-ox — Real-Obsidian e2e trust step leaves Obsidian's Settings window active, so modals mount invisibly and keys reach the editor

[Bead Pages](../README.md) / bob-cli-ox

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-om.land` · **Size:** small
**Created:** 2026-11-21 16:58:07 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-np][1] | Same real-Obsidian runners; the short-TMPDIR launch fix is needed to reproduce |
| related | [bead:bob-cli-nq][2] | Undiagnosed real-key Ctrl+J failure under Xvfb; may be this Settings-window focus trap |
| related | [bead:bob-cli-nr][3] | Undiagnosed real-key Ctrl+K failure under Xvfb; may be this Settings-window focus trap |
| related | [bead:bob-cli-pv][4] | Adjacent real-Obsidian e2e window-focus defect (Settings window left active); same focus/activeWindow area |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-np/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nq/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nr/README.md
[4]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-pv/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-plugins scripts/obsidian-record-card-e2e.cjs trustCommunityPlugins (and the runners that copy or import it)`

Proposed by bob-cli-om.10 (note #2, PROPOSED FOLLOW-UP), triaged by bob-cli-om.land.

`trustCommunityPlugins` (bob-plugins `scripts/obsidian-record-card-e2e.cjs:661`, copied or imported by obsidian-intention-card-e2e, obsidian-projects-ui-e2e, obsidian-title-block-e2e, obsidian-title-slot-spike, and obsidian-prose-field-e2e) clicks "Trust author and enable plugins". In Obsidian 1.15 that opens Settings as a separate window, which becomes `window.activeWindow`. Under Xvfb nothing refocuses the vault window, so every `Modal` afterwards mounts in the Settings document: it reports "open" but is invisible, and trusted CDP keys go to the editor.

Repro: on athena (Obsidian 1.15.1, Xvfb), run `xvfb-run -a node scripts/obsidian-record-card-e2e.cjs -e /snap/obsidian/current/app/obsidian` (TMPDIR=/tmp/<short>; see bob-cli-np) on a fresh profile that still needs the trust click. After trust, evaluate `window.activeWindow === window`; it is false while the Settings window is open.

om.10 fixed only `scripts/obsidian-prose-field-e2e.cjs` (around lines 300-395): it finds the Settings CDP target, closes it, and dispatches a main-window focus, checking `window.activeWindow === window && window.activeDocument === document`. Fold that into the shared trust step so every runner gets it.


Real-Obsidian runners that open a Modal after the trust click get invisible modals and keys that go to the editor, which looks like product focus or dispatch bugs. This may explain undiagnosed real-key failures such as bob-cli-nq and bob-cli-nr.

## Notes

[2026-11-24T19:12:32Z · bob-cli-pl.4.1.land] Related diagnostic from bob-cli-pl.4.1.3 note #1: its home-card runner imports trustCommunityPlugins from obsidian-record-card-e2e.cjs, which still returns immediately after trust.click() without asserting main-window focus. Phase saw no Task Card on both an untyped control and a ^prj note. This is a candidate explanation, not a confirmed reproduction of ox; no +1 or new duplicate filed. Home-card landing repair will validate activeWindow/activeDocument before restoring the omitted Task Card acceptance.

## +1 Evidence

> **+1** by `bob-cli-px.6` · 2026-11-24 16:02:35 EST
> **Observed since:** 2026-11-24 15:31:41 EST
>
> In the Mail Close scratch-vault run on macOS Obsidian 1.14.4, the trust prompt opened a separate about:blank Settings target; window.activeWindow === window and window.activeDocument === document were both false, so the card mounted invisibly. Closing that Settings CDP target, activating the vault target, and restoring focus made the card visible; all four screenshots then captured. This independently reproduces the shared trust-helper focus failure.
>
> **References:** file:explicit:91758fc9fdedaa22e257bcbf

## References

- file:explicit:91758fc9fdedaa22e257bcbf

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ox: Real-Obsidian e2e trust step leaves Obsidian's Settings window active, so modals mount invisibly and keys reach the editor [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-om.land][1] | Verify status and links after linking and readying | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-om.land/README.md

<!-- sase:referenced-by:end -->
