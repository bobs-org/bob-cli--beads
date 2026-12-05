# Bead: bob-cli-uk.4 — Plugin data layer: normalizers and report models keep descriptions

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.4` · **Size:** small
**Created:** 2026-12-05 12:35:00 EST · **Closed:** 2026-12-05 14:12:09 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

plugin_data: carry choice and field descriptions through every bob-plugins normalizer and report model, plus one shared lookup helper that later card phases call.

## Notes

[2026-12-05T19:11:52Z · bob-cli-uk.4] PROPOSED FOLLOW-UP: bob-cli docs generated drift — docs/reference/glossary.md and docs/develop/decisions.md are out of date on clean master (bob-docs gen --check); already noted on bob-cli-s9.14.1.5 / bob-cli-s9.14.1.3 / bob-cli-sc

[2026-12-05T19:12:00Z · bob-cli-uk.4] PROPOSED FOLLOW-UP: test-editor-update-cpu-performance.cjs expanded editor workload exceeds CPU budget under load (typing 58.30>47.5, later cursor 37.73>34.5); already tracked on bob-cli-t6.2, bob-cli-t2.9, bob-cli-s9.14.1.5

[2026-12-05T19:12:09Z · bob-cli-uk.4] plugin_data: albumChoiceEntry/albumChoiceShape/albumFieldShape carry optional descriptions; albumChoiceDescription and albumFieldDescription look up local-first then patch from a current report; header models keep the key; NH 551 passes track field+value without stringifying extra keys. npm run build, targeted album tests (95), track e2e self-test, and bob plugins sync passed. Full npm test: 11353 unit pass; track e2e self-test failed only when BOB_CLI_BIN pointed at a vanished debug bob (passes with PATH bob); perf expanded-editor budget miss matches prior beads. Plugin inventory docs:check is current; bob-cli glossary/decisions drift is on clean master.

## Dependencies

- **Depends on:** [bob-cli-uk.1](bob-cli-uk.1.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.7](bob-cli-uk.7.md) ◐ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.8](bob-cli-uk.8.md) ✓ · ⧖ 2026-12-05
- **Blocks:** [bob-cli-uk.9](bob-cli-uk.9.md) ◐ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.4](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.4/README.md) | [bob-cli-uk.4](bob-cli-uk.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@1b106b0`](https://github.com/bobs-org/bob-plugins/commit/1b106b026c19bb146f0f01610ff5673027413fb1) | feat(albums): carry choice and field descriptions through plugin data | [bob-cli-uk.4](bob-cli-uk.4.md) | 2026-12-05 14:13:32 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uk.4][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.4/README.md

<!-- sase:referenced-by:end -->
