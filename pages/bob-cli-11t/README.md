# Bead: bob-cli-11t — Structured route\_lookalike warning in bob gcal note JSON and a Bob Mac Capture Command-E fix-it

[Bead Pages](../README.md) / bob-cli-11t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-11c.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-11c.land/README.md) · **Size:** large
**Created:** 2026-12-20 17:03:13 EST

## Description

\## Feature proposal

Proposed by bob-cli-11c.1 (PROPOSED FOLLOW-UP note #1), planned as out of scope in plan:202612/gcal_private_note_editing.md ("Out of scope and follow-ups"); triaged by the bob-cli-11c land agent.

bob gcal now warns `` `love` is a route · save it as @love? `` (internal `NoteIssue` kind `route_lookalike`) when a private event note's prose line is a bare valid route name, and interactive TTY surfaces offer a [Y/n/e] fix (`decisions:interactive-note-surfaces-ask-before-a-route-name-becomes-prose`). JSON callers such as Bob Mac Capture's Command-E event-note editor only receive the human warning string in the schema-1 `warnings` array, so the Mac cannot offer a one-tap fix. Proposal: add an additive structured warning field to `bob gcal note -f json` write/preview output (kind, span, suggested `@route` rewrite) and teach Bob Mac Capture Command-E to show a "save as @route" fix-it from it. Coordinate both repos (bob-cli contract first, then bob-mac-capture), keep schema 1 byte-identical for existing readers, and optionally consider orphan clearing in Command-E in the same pass.


The bob-cli-11c epic's invariants forbid JSON schema changes ("additive warning strings only; `bob gcal note -l -a -f json` stays byte-identical") and it was scoped to bob-cli's terminal surfaces only; a structured warning field plus the Mac UI is a cross-repo contract change (`decisions:mac-capture-is-a-thin-client`).

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11t: Structured route_lookalike warning in bob gcal note JSON and a Bob Mac Capture Command-E fix-it [open]"]
```
