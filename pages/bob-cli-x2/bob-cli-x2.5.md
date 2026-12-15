# Bead: bob-cli-x2.5 — Turn the feature on in Bryan's config

[Bead Pages](../README.md) / [bob-cli-x2](README.md) / bob-cli-x2.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.91.plan` · **Assignee:** `bob-cli-x2.5` · **Size:** small
**Created:** 2026-12-11 11:58:27 EST · **Closed:** 2026-12-11 14:49:47 EST
**Plan:** [202612/agent\_signed\_record\_notes.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/agent_signed_record_notes.md)

## Description

rollout: add the `agent.name_env` block to the chezmoi-managed bob config, smoke-test signed and unsigned output with a freshly built bob against a scratch vault, apply per the chezmoi repo's rules, and do any accepted memory work.

## Notes

[2026-12-11T19:49:19Z · bob-cli-x2.5] PROPOSED FOLLOW-UP: Trim docs/reference pages back under the 6000-word budget — `just docs-check` fails lint on base (f969bc3b) with configuration.md 6113, json-outputs.md 6059, vault-format.md 6042 words (cap 6000 for reference/); this epic's cli-engine/cli-capture doc additions grew all three pages. Reproduces identically on the clean tree; not caused by this phase.

[2026-12-11T19:49:26Z · bob-cli-x2.5] Fixed docs/reference/configuration.md agent-name grammar `{0,64}` -> `{0,63}` to match src/native/agent_signature.rs (max 64 chars); verified with a fresh build that a 64-char SASE_AGENT_NAME signs and a 65-char one warns agent_name_invalid and writes unattributed.

[2026-12-11T19:49:47Z · bob-cli-x2.5] Rollout done. chezmoi home/dot_config/bob/config.yml gains `agent.name_env: [SASE_AGENT_NAME, AI_AGENT]` (decisions ai_agent_fallback=yes, lead_glyph=robot); home/sase/memory/obsidian.md gains the records-only-through-bob rule (memory_record_writes=yes; no decisions/glossary edits). Smoke-tested a fresh debug build of bob-cli master f969bc3b with BOB_CONFIG_FILE=edited chezmoi source and a scratch dated_notes album vault (real vault never touched): records new -d signs `*2026-12-11 14:05 · 🤖 research.91.grk* — Spicy broth` + stderr `🤖 signed as research.91.grk (SASE_AGENT_NAME)`; `env -u SASE_AGENT_NAME -u AI_AGENT` gives today's unsigned bytes; AI_AGENT-only signs as claude-code_2-1-341_agent; SASE_AGENT_NAME wins over AI_AGENT; SASE_AGENT_NAME=1 warns agent_name_invalid with no fall-through; capture --dry-run create/update signed+unsigned match, JSON agent field non-null/null correctly, and capture update bytes == records update -n -d bytes; real scratch update -n signs once, re-adding the signed text keeps it verbatim, tidy -d is a no-op on signed leads and restamps a date-colon lead unsigned. Installed bob 0.8.0 accepts the edited config and writes unsigned. Chezmoi commit hook (`chezmoi update -a --force`) applies on host commit. Also fixed a {0,64}->{0,63} grammar typo in docs/reference/configuration.md; docs-check budget failure is pre-existing (PROPOSED FOLLOW-UP noted).

## Dependencies

- **Depends on:** [bob-cli-x2.1](bob-cli-x2.1.md) ✓ · ⧖ 2026-12-11
- **Depends on:** [bob-cli-x2.2](bob-cli-x2.2.md) ✓ · ⧖ 2026-12-11
- **Depends on:** [bob-cli-x2.4](bob-cli-x2.4.md) ✓ · ⧖ 2026-12-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-x2.5](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-x2.5/README.md) | [bob-cli-x2.5](bob-cli-x2.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`7317229`](https://github.com/bobs-org/bob-cli/commit/73172297db6167b81e589312c80e26681d9c139e) | docs(config): match the agent name grammar to its 64-character limit | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:50:52 EST |
| chezmoi | [`chezmoi@ccac579`](https://github.com/bbugyi200/dotfiles/commit/ccac579c6a93dbb620adc9ad6fc9d1b757dddb6b) | feat(bob-config): sign agent record notes with SASE\_AGENT\_NAME or AI\_AGENT | [bob-cli-x2.5](bob-cli-x2.5.md) | 2026-12-11 14:51:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-x2.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-x2.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.5/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-x2.land/README.md

<!-- sase:referenced-by:end -->
