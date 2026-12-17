# Bead: bob-cli-10k.3 — Carry the effective producer through every reference creation route

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.3` · **Size:** medium
**Created:** 2026-12-17 10:21:30 EST · **Closed:** 2026-12-17 12:21:49 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

create: Wire both CLI inputs, inheritance, replacement, previews, marker composition and history in bob-cli.

## Notes

[2026-12-17T17:21:49Z · bob-cli-10k.3] Wired -g/--agent and -u/--agent-url through every bob ref create route: parse before side effects (exit 2 for URL-without-name or invalid values), resolve one effective pair after family selection, inherit on reread/overwrite and replace together (omitted URL clears). Markers, overwrite stamps, frozen notes, queued PDF members, and attributed -d/-d -j previews carry the pair; no-flag captures omit it; audio-only attach and ingest stay unattributed. Verified producer CLI tests (invalid, first-capture stamp/omit, reread inherit, overwrite replace+JSON, live overwrite PDF/note agreement, collection dry-run, output path), help order, frozen-frontmatter unit test, just docs-gen, and just docs-check. No leftover --epic-symbol entries.

[2026-12-17T18:02:28Z · bob-cli-10k.3--1] Recovered just check: registered bob ref create --agent and --agent-url as FreeText in the completion kinds table so every_value_arg_has_a_decision passes.

## Dependencies

- **Depends on:** [bob-cli-10k.1](bob-cli-10k.1.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [bob-cli-10k.5](bob-cli-10k.5.md) ✓ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.3.md) | [bob-cli-10k.3](bob-cli-10k.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`63aef12`](https://github.com/bobs-org/bob-cli/commit/63aef12f4636075e76aa03874930d13896213c21) | feat(ref): credit synthesis agents on bob ref create | [bob-cli-10k.3](bob-cli-10k.3.md) | 2026-12-17 13:43:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-10k.3--2][1] | Choose bead_action for host commit of the create-route wiring after just check passed | 1 |
| read-by | [agent:bob-cli-10k.7][2] | Review completed earlier phases and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-10k.3.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.7/README.md

<!-- sase:referenced-by:end -->
