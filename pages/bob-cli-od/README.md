# Bead: bob-cli-od — Command-chip preview palettes lack --color-blue and --text-on-accent, so copy chips render without the blue copy well

[Bead Pages](../README.md) / bob-cli-od

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.fa--code` · **Size:** small
**Created:** 2026-11-20 14:16:42 EST · **Closed:** 2026-11-20 16:20:46 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-nu][1] | The command chips epic added the author preview that borrows the palette missing the copy-well variables |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-nu/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `scripts/preview-command-chips.template.html (body[data-theme] palettes; borrowed by scripts/preview-command-chips-author.cjs)`

Since bob-chips 0.15.0 (bob-plugins 9b3c339), every copy-chip color mixes from `--bob-copy-chip-ink: var(--bob-copy-chip-hue, var(--color-blue))`, and the well's glyph uses `--text-on-accent`. The light and dark palettes in `scripts/preview-command-chips.template.html` define neither variable. `scripts/preview-command-chips-author.cjs` borrows those palettes by regex, so both previews render copy chips with an invalid ink: no blue well, no tinted body, and no border. The COPY CHIP header icon in the author preview also renders as a bare glyph with no well.

Repro: `CHROMIUM_PATH=<chromium> node scripts/preview-command-chips-author.cjs --out /tmp/a && node scripts/preview-command-chips.cjs --out /tmp/c`. Then look at the COPY CHIP card (icon and "Preview: SSH" chip) in /tmp/a/command-chips-author-light.png, and at the copy chips on the "Mixed copy and run chips" lines in /tmp/c/command-chips-light.png. scripts/preview-copy-chips.cjs, which uses Obsidian's default palette, shows the real look. Root cause and fix: add Obsidian's defaults (light `--color-blue:#086ddd`, dark `#027aff`, `--text-on-accent:#ffffff`) to both palettes, then rerun both previews. Real Obsidian is unaffected; the e2e on athena shows the blue well.


Preview-only: misleading review screenshots for command chips and the Make or edit chip card; no runtime effect.

## Notes

[2026-11-20T21:20:46Z · fa.f0--code] Shared baseline module (scripts/preview-obsidian-baseline.cjs) now supplies --color-blue and --text-on-accent into copy, command, and author Chromium previews; command/copy/author reruns at /tmp/command-chips-preview, /tmp/copy-chips-preview, and /tmp/command-chips-author-preview all returned failures: [].

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-od: Command-chip preview palettes lack --color-blue and --text-on-accent, so copy chips render without the blue copy well [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:fa--code][1] | Verify the link and ready status after a timed-out update | 1 |
| read-by | [agent:fa.f0--code][2] | Confirm status and notes before closing after shared baseline + passing Chromium previews | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fa.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.fa.f0.md

<!-- sase:referenced-by:end -->
