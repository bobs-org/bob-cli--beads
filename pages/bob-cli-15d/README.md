# Bead: bob-cli-15d — Re-import the New snippet docs image at 2x once a bob-mac-capture master run is green

[Bead Pages](../README.md) / bob-cli-15d

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-13o.land--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-13o.land.md) · **Size:** xsmall
**Created:** 2026-12-23 16:13:30 EST

## Description

`docs/images/new-snippet-card.png` and `new-snippet-card-dark.png` in bob-mac-capture are
560x238. They came from a CI run whose hosted renders used the runner's 1x display.
Since `bf20e51b`, `RenderFixtureWriter.writeHosted` draws at scale 2, so a newer run has
the sharp 1120x476 images.

`just docs-media` imports only from the newest green master run. On 2026-12-23 that was
`76b4b681` (run 51406704632). The run of `bf20e51b` (51428952096) ended without a result
because GitHub found no Mac runner.

To do, in bob-mac-capture:

1. Wait until `gh run list -b master -w ci.yml -s success -L 1` shows `bf20e51b` or newer.
2. Run `just docs-media`. Check that both card images are 1120 pixels wide, and look at
   them in light and dark. Look at any other image the import changes.
3. Run `just docs-check` and commit.

Proposed by bob-cli-13o.6 (note 2). Left out of the tale plan:202612/finish_new_snippet_card.md
because no green run was new enough.

---

\## Bug

- **Location:** `bob-mac-capture docs/images/new-snippet-card.png and new-snippet-card-dark.png`

Run file docs/images/new-snippet-card*.png in bob-mac-capture: both report 560 x 238 instead of 1120 x 476.

The New snippets docs page shows a blurry card on every Retina display.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-15d: Re-import the New snippet docs image at 2x once a bob-mac-capture master run is green [open]"]
```
