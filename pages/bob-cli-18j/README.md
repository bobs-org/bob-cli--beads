# Bead: bob-cli-18j — A failed Task Card write runs twice and then says nothing

[Bead Pages](../README.md) / bob-cli-18j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-17y.1.land/README.md) · **Size:** small
**Created:** 2026-12-26 19:21:18 EST

## Description

Proposed by bob-cli-17y.1.6 (note #1, PROPOSED FOLLOW-UP), confirmed by the bob-cli-17y.1 land agent by reading the code on bob-plugins 99df9d80. The code dates from 73cd4b0c (2026-10-06), so the epic did not cause it.

`runInboxRoutedCommit` in `plugins/bob-navigation-hotkeys/src/455-picker-inbox-route-gate.js` opens with a `try` that holds both the "does a route apply?" checks and `return await runWrite()`. Its `catch` calls `runWrite()` again and turns a second error into `return false`. So when no inbox route applies, which is the common case, a write that throws runs twice and then fails without a message.

Fix: keep only the checks inside the `try`. Call `runWrite()` once outside it, and let its error reach the caller or show one Notice. The move branch further down also returns false with no message when its write throws, so give it the same Notice. The Agent stage already catches its own file errors and says "Could not update the task"; the other Task Card stages rely on this helper.

Add tests with a writer that throws: it is called once, and the person is told.

---

\## Bug

- **Location:** `bob-plugins plugins/bob-navigation-hotkeys/src/455-picker-inbox-route-gate.js::runInboxRoutedCommit`

Open the Task Card on a task in a note that is not an inbox, with a stage writer that throws (a full disk, or a stub in the modal harness). The writer is called twice, runInboxRoutedCommit returns false, and no Notice appears.

A failed write is tried twice and the person is never told that nothing was saved.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-18j: A failed Task Card write runs twice and then says nothing [open]"]
```
