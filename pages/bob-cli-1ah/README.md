# Bead: bob-cli-1ah — Review footer keeps its words shed after a narrow window is widened again

[Bead Pages](../README.md) / bob-cli-1ah

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1a5--1](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1a5.md) · **Size:** small
**Created:** 2026-12-29 14:50:37 EST

## Description

The review footer drops words when the Obsidian window gets narrow, but does not put them back when the window gets wide again. They return only when the footer next repaints, for example when the caret moves to another task.

**Root cause (from reading the code):** `observeFreshnessFooterWidth(el)` watches only the footer item itself with a `ResizeObserver`. The status bar is as wide as its content, so once words are shed the item is only as wide as the words that remain. Widening the window then leaves the item's size unchanged, the observer does not fire, and `freshnessFooterFit` never runs again. Narrowing works because the cap on the status bar squeezes the item.

**Fix direction:** also refit when the window or the status bar's available width grows (a `resize` listener, or an observer on an element that follows the window's width). `freshnessFooterFit` already starts from every slot and sheds from there, so rerunning it is enough. Add a wide, narrow, wide case to `scripts/obsidian-review-footer-width-e2e.cjs`, which today only runs from wide to narrow.

Seen while removing machine capacity from the footer (`bob-cli-1a5`). That change does not cause it: the code before it behaves the same.

---

\## Bug

- **Location:** `plugins/bob-ledger-tools/src/240-plugin-freshness-status.js observeFreshnessFooterWidth (bob-plugins)`

In real Obsidian, open a note with tasks in several review groups and put the caret on one, so the review footer shows all its words at 1400 px. Narrow the window to 480 px: the footer sheds words. Widen it back to 1400 px without moving the caret: the words stay shed. Move the caret to another task: they return. Seen in isolated real Obsidian on athena, both with and without the bob-cli-1a5 change.


After any narrow spell (a split screen, a resized window) the footer hides review counts and hints that would fit, until the caret moves to another task. Nothing is lost.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ah: Review footer keeps its words shed after a narrow window is widened again [open]"]
```
