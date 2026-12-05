# Bead: bob-cli-uj.2 — Outline-safe \`bob albums update\`: preserve, refuse, and reparent

[Bead Pages](../README.md) / [bob-cli-uj](README.md) / bob-cli-uj.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7r.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7r.final.w0.md) · **Assignee:** `bob-cli-uj.2` · **Size:** medium
**Created:** 2026-12-05 07:53:57 EST
**Plan:** [202612/album\_subtracks.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_subtracks.md)

## Description

outline_updates: make every `bob albums update` choice op and the span writer carry mapping-form choices intact (today `choice.add` and `choice.move` silently drop them). Refuse removing a choice that has children, and refuse turning an outlined field into a list. Add `parent` to `choice.add` and `choice.set`, with cycle and descendant exclusion and compaction back to the string form. Return a dry-run `tracks` consequence that names the moved and rewritten pages.

## Dependencies

- **Depends on:** [bob-cli-uj.1](bob-cli-uj.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.11](bob-cli-uj.11.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uj.12](bob-cli-uj.12.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uj.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uj.2/README.md) | [bob-cli-uj.2](bob-cli-uj.2.md) | 0 |
