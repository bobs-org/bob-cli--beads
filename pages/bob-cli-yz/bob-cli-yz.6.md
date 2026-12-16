# Bead: bob-cli-yz.6 — Seed capture.tags in the chezmoi bob config

[Bead Pages](../README.md) / [bob-cli-yz](README.md) / bob-cli-yz.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6u.plan](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.research.6u.plan.md) · **Assignee:** `bob-cli-yz.6` · **Size:** xsmall
**Created:** 2026-12-15 09:46:47 EST · **Closed:** 2026-12-15 19:49:19 EST
**Plan:** [202612/percent\_o\_tag\_family.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/percent_o_tag_family.md)

## Description

tag-chezmoi-catalog: open the chezmoi linked repo with /sase_repo, add the commented capture.tags block to home/dot_config/bob/config.yml, and verify bob loads it with no warnings.

## Notes

[2026-12-16T00:49:19Z · bob-cli-yz.6] Added the commented capture.tags seed block (six_agent_a: agent a, agent_plan, agent_research, "off", "on", hide) inside capture: in chezmoi home/dot_config/bob/config.yml, after route_scope_expand. Verified with a release bob built from bob-cli master 0425f506 (grammar 50), BOB_CONFIG_FILE pointed at the edited file, SASE_AGENT_NAME/AI_AGENT unset: capture-complete 'Walk the dog %o:' gives context task_tag with rows agent, agent_plan, agent_research, off, on, hide in that order, agent accelerator a, no warnings key, empty stderr; capture-parse 'Walk the dog %o:hide' is ok with no warnings. I confirmed bob reads the file: a temp copy with hide moved first plus bad entries reordered the menu and emitted the expected capture.tags warnings. The plan's probe 'x %o:' cannot open the menu because a leading lowercase x is the Pomodoro close token (directive context, 0 rows, with or without config); use a normal title instead. The chezmoi change is committed by this run's finalizer.

## Dependencies

- **Depends on:** [bob-cli-yz.3](bob-cli-yz.3.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-yz.6](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.6/README.md) | [bob-cli-yz.6](bob-cli-yz.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@07d0b72`](https://github.com/bbugyi200/dotfiles/commit/07d0b721e1a3ae5b9c2a9a58630abc7a8f5e33d6) | feat(bob): seed capture.tags with the six-tag %o: catalog | [bob-cli-yz.6](bob-cli-yz.6.md) | 2026-12-15 19:50:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-yz.6][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-yz.6/README.md

<!-- sase:referenced-by:end -->
