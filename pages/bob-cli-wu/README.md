# Bead: bob-cli-wu — Hold input until Bob answers the item-start . → @ alias so a fast .1z reaches its route scope

[Bead Pages](../README.md) / bob-cli-wu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-we.land` · **Size:** medium
**Created:** 2026-12-10 13:35:58 EST

## Description

\## Feature proposal

Make a fast `.1z` (and any fast item-start `.` followed by route text) reach the route bob's `.` → `@` item-start alias creates. Today in bob-mac-capture `CapturePanelModel.isMeaningChangingAlias` returns false for an item-start `.` (cursorUTF8 < 2), so the alias rewrite runs without `holdInputUntilRewrite`. A key typed before bob answers retires the in-flight rewrite (`invalidateRewrite`), just like a paste, and the draft stays a literal `.1z`. No route scope, no expansion. Pinned by `CaptureRouteScopeExpansionHostedTests.testDotTypedFasterThanItsAliasStaysLiteral`. Typing `.` and then `1z` after the alias lands does expand (`testDotAliasThenRapidOneZExpandsThroughTheAlias`).

Proposal: hold input until the item-start `.` alias reply arrives (as the `x`/`s` meaning-changing aliases already do), or replay the held keys onto the rewritten `@`. Then flip the pinned test to expect `@sase_blog_zettel/`. Measure the added hold against the keystroke budget (decisions:capture-keystrokes-have-latency-budgets), and keep a pasted `.1z` literal.

Proposed by bob-cli-we.6 note #4. Triaged by the bob-cli-we land agent.


This is how the pre-existing item-start alias handles fast typing; a fast `.sa` stays literal too, so route scopes did not cause it. It fails safe: the literal text is ordinary capture text, never a wrong route. The bob-cli-we plan assumed the alias lands before `1z` is typed and fixed "a pasted `.1z` stays literal". Changing when the panel holds input is a cross-cutting alias-policy change with its own latency tradeoff.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-wu: Hold input until Bob answers the item-start . → @ alias so a fast .1z reaches its route scope [ready]"]
```
