# Bead: bob-cli-x2.3 — bob-cli signer config, resolver, lead grammar, and records CLI

[Bead Pages](../README.md) / [bob-cli-x2](README.md) / bob-cli-x2.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.91.plan` · **Assignee:** `bob-cli-x2.3` · **Size:** medium
**Created:** 2026-12-11 11:58:27 EST · **Closed:** 2026-12-11 13:31:34 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

## Description

cli-engine: add the `agent.name_env` config block, a generic resolver, the tolerant signed-lead reader, and the signing writer. Thread the signer through the records planners into `bob records new` and `bob records update -n`, keep tidy from ever signing, add the additive JSON field and warnings, and update records/config/JSON/vault-format docs. Capture call sites pass no signer yet.

## Notes

[2026-12-11T18:31:13Z · bob-cli-x2.3] PROPOSED FOLLOW-UP: lib test native::highlights_ref::tests::book_birth::missing_books_note_births_a_project_and_is_byte_stable fails identically on the clean base tree (verified in a HEAD worktree); unrelated to agent-signed record notes

[2026-12-11T18:31:20Z · bob-cli-x2.3] PROPOSED FOLLOW-UP: just docs-check word budgets already exceed caps on the clean base tree (configuration.md 6108, json-outputs.md 6367, vault-format.md 6622 vs 6000 cap), so the lint red is pre-existing and not from the agent-signed docs additions

[2026-12-11T18:31:34Z · bob-cli-x2.3] cli-engine done: agent.name_env config (src/native/config/agent.rs) + generic resolver (src/native/agent_signature.rs); tolerant signed-lead reader/signing writer (note_stamp.rs, Canonical carries signer, unsigned canonical stays verbatim per sign_canonical=no); signer threaded through planners into records new/update -n with agent:None at show/envelope/capture sites, tidy never signs; additive JSON agent field + agent_config_invalid/agent_name_invalid warnings; dim signed-as stderr; docs in records.md, configuration.md, json-outputs.md, vault-format.md + obsidian.md rule via memory skill. Verified: cargo fmt clean, full clippy gate clean, lib 9537 passed (1 pre-existing book_birth failure reproduced on clean HEAD worktree, noted as follow-up), cli records:: 101 passed incl 6 new agent tests, cli capture:: 2469 passed, docs_reference passed. docs-check word-budget red is pre-existing on base (noted as follow-up).

## Dependencies

- **Blocks:** [bob-cli-x2.4](bob-cli-x2.4.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.3/README.md) | [bob-cli-x2.3](bob-cli-x2.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`f3b20fd`](https://github.com/bobs-org/bob-cli/commit/f3b20fdc17bba32f9db1f877436fd04d64a1a960) | feat(records): sign dated record notes with the configured agent name | [bob-cli-x2.3](bob-cli-x2.3.md) | 2026-12-11 13:32:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x2.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-x2.4][2] | Need to see what the cli-engine phase landed and its notes | 1 |
| read-by | [agent:bob-cli-x2.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.3/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.4/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md

<!-- sase:referenced-by:end -->
