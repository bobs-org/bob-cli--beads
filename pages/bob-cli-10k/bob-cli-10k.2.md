# Bead: bob-cli-10k.2 — Resolve hosted agent pages in SASE and export them to hooks

[Bead Pages](../README.md) / [bob-cli-10k](README.md) / bob-cli-10k.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.9n.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.9n.plan.md) · **Assignee:** `bob-cli-10k.2` · **Size:** medium
**Created:** 2026-12-17 10:21:30 EST · **Closed:** 2026-12-17 10:59:48 EST
**Plan:** [202612/ref\_agent\_sidecar\_links.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/ref_agent_sidecar_links.md)

## Description

hosted: Share local resolution between file hook dispatch and the agent url command. Test replay and session identity.

## Notes

[2026-12-17T15:59:48Z · bob-cli-10k.2] hosted done in sase checkout: shared AgentUrlBatchCache lookup (snapshot-once registry, local-only, errors/timeouts->None), agent_url persisted beside agent_name in batch payload (batch id still event-only), runner exports SASE_FILE_HOOK_AGENT/URL from stored payload only and clears inherited values, new sase agent url NAME [-C DIR|--cwd DIR] (one HTTPS URL or quiet nonzero), docs updated (prompts-and-tools, plugin-api, regenerated cli/agent + completion spec), coordination note left on sase-1yx.8. Verified: 20 new tests pass, file_hook_engine+parser suites 102 passed, ruff/mypy/symvision/check_docs/completion-spec/docs-render clean. Full just check not run (checkout venv incomplete in-turn; borrowed sibling venv for tests).

## Dependencies

- **Blocks:** [bob-cli-10k.6](bob-cli-10k.6.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-10k.2](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10k.2/README.md) | [bob-cli-10k.2](bob-cli-10k.2.md) | 0 |
