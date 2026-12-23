# Bead: bob-cli-12d.1.5 — Prove the clients agree and publish the terminology

[Bead Pages](../README.md) / [bob-cli-12d.1](bob-cli-12d.1.md) / bob-cli-12d.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-12d--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-12d.md) · **Assignee:** `bob-cli-12d.1.5` · **Size:** small
**Created:** 2026-12-22 00:06:37 EST · **Closed:** 2026-12-22 19:42:25 EST
**Plan:** [202612/agent\_walk.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_walk.md)

## Description

reference: Check the landed clients against one shared example, reconcile the bob-cli docs, apply the accepted memory decisions and regenerate the site.

## Notes

[2026-12-23T00:42:25Z · bob-cli-12d.1.5] The clients agree on the shared A2 example, run from one set of files: bob walks and the Obsidian queue both report 5, needs_you, 'Agents: 1 needs you · 1 failed · 3 to review', and the Mac fixture's agent_walk equals bob's output. ]a makes five stops (needs you, failed, three reviews) and then wraps; accepting the first agent drops the count to 4 and the next ]a lands on the failed task; with nothing waiting there is no mark. agent-attention.json is byte-identical in all three repos and walks-agents.json in bob-cli and bob-mac-capture. Live vault, counts only: bob and the plugin model both 8 (1 needs you, 7 review). Passed: 47 bob walks CLI tests, 143 plugin agent-walk and selector tests, 322 plugin tests for the other walks, just docs-gen, just docs-check. Not rerun: just check (no Rust changed) and the Swift tests (no Swift here); macOS CI run 51136353851 is green on e1c70167, which contains the a mark. The landed Mac commit's own run 51111239483 was still queued. Not checked: a live Obsidian window or the running Mac app. Docs: docs/walks.md. Memory: added glossary:agent-walk and decisions:agent-walk-counts-waiting-tasks; updated glossary:walker-footer, glossary:today-walk, and the back-link on decisions:idle-capture-mirrors-walk-attention.

## Dependencies

- **Depends on:** [bob-cli-12d.1.3](bob-cli-12d.1.3.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [bob-cli-12d.1.4](bob-cli-12d.1.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-12d.1.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md) | [bob-cli-12d.1.5](bob-cli-12d.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`2d85cd4`](https://github.com/bobs-org/bob-cli/commit/2d85cd4d73eb2284487dbf618b6fe1da62197710) | docs(walks): define the agent walk and record what its count means | [bob-cli-12d.1.5](bob-cli-12d.1.5.md) | 2026-12-22 19:43:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-12d.1.5][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-12d.1.5/README.md

<!-- sase:referenced-by:end -->
