# Bead: bob-cli-wy — bob-mac-capture RenderFixtureWriter renders CompletionList blank and inverts light-appearance hierarchical styles

[Bead Pages](../README.md) / bob-cli-wy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-wm.land` · **Size:** medium
**Created:** 2026-12-10 16:15:33 EST

## Description

\## Bug

- **Location:** `bob-mac-capture RenderFixtureWriter (design-render test harness)`

Reported by bob-cli-wm.4 (mac-home-rows phase of epic bob-cli-wm), PROPOSED FOLLOW-UP note #2. Triaged by the bob-cli-wm land agent.

Two defects in bob-mac-capture's RenderFixtureWriter design-render harness:

1. CompletionList renders blank. ImageRenderer leaves ScrollView content empty. The existing alias-tip-route-* renders also show an empty list. CaptureHomeRouteScopeDesignTests (commit 18f8b442) works around it by drawing the header plus CompletionRow, now `internal`, in a flat stack.
2. Light-appearance renders invert hierarchical styles: `.secondary` draws black and `.primary` gray. Examples are the we.5 ALBUMS header and every row stem. The likely cause is that the harness sets `colorScheme` without a matching aqua NSAppearance. Dark renders read correctly.

Reproduce. Run the hosted design-render tests (for example CaptureHomeRouteScopeDesignTests and the alias-tip-route-* renders) through `scripts/dev/macos-ci-check`. Then inspect the produced PNGs: the list body is empty, and the light variants show inverted primary/secondary contrast. Agent hosts have no Swift toolchain, so GitHub Actions is the only runner.


Design renders are the only visual review agents get for Mac capture UI. Blank lists and inverted light styles hide real regressions and force per-test workarounds that draw rows outside their real container. bob-cli-wm.4 could review dark renders only.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wy: bob-mac-capture RenderFixtureWriter renders CompletionList blank and inverts light-appearance hierarchical styles [ready]"]
```
