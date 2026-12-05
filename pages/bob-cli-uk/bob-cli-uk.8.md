# Bead: bob-cli-uk.8 — Record Card \`=\` picker: two-line choice rows and the field rule

[Bead Pages](../README.md) / [bob-cli-uk](README.md) / bob-cli-uk.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.7y.final.w0](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.7y.final.w0.md) · **Assignee:** `bob-cli-uk.8` · **Size:** small
**Created:** 2026-12-05 12:35:00 EST · **Closed:** 2026-12-05 14:44:02 EST
**Plan:** [202612/album\_choice\_descriptions.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/album_choice_descriptions.md)

## Description

record_picker: after bob-cli-uj.11 closes, render two-line choice rows with the field rule above them in the Record Card picker, and add description tooltips to the record sheet's choice chips.

## Notes

[2026-12-05T19:43:32Z · bob-cli-uk.8] PROPOSED FOLLOW-UP: bob-plugins npm test perf flakes (expanded editor workload timeout ~30s+, tree-index/synthetic-editor CPU budgets) fail identically on the clean base tree under load; unit suite 11363 pass 0 fail. Track as flake/perf-budget work, not a uk.8 regression.

[2026-12-05T19:43:47Z · bob-cli-uk.8] PROPOSED FOLLOW-UP: bob-cli just docs-check reports generated drift for docs/reference/glossary.md and docs/develop/decisions.md on a clean tree (likely an in-flight memory edit by another phase, e.g. uj.12 glossary:track-card); bob-plugins lint and inventory gates pass. Regenerate via just docs-gen when the memory writes land.

[2026-12-05T19:44:02Z · bob-cli-uk.8] Record picker carries descriptions: 242n model (descriptions + recordCardFieldRule), 242r plumbing (fieldRule/hasDescriptions), 242o two-line rows with aria-describedby + field-rule line, 242q/242o typed-stage rule, 242i/242j chip tooltips, styles, docs/record-card.md. Verified: choice-pickers 18/18, record-card/record-sheet/album suites 199 pass, unit 11363 pass 0 fail, build+inventory+lint green, bob plugins sync ok. Two perf flakes + bob-cli docs drift reproduce on clean base, recorded as follow-ups.

## Dependencies

- **Depends on:** [bob-cli-uj.11](../bob-cli-uj/bob-cli-uj.11.md) ✓ · ⧖ 2026-12-05
- **Depends on:** [bob-cli-uk.4](bob-cli-uk.4.md) ✓ · ⧖ 2026-12-05

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.bob-cli-uk.8](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md) | [bob-cli-uk.8](bob-cli-uk.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@e7a3291`](https://github.com/bobs-org/bob-plugins/commit/e7a32914cfc002bd3aa6381e525e6876ee90804c) | feat(record-card): show choice descriptions and the field rule in the = picker | [bob-cli-uk.8](bob-cli-uk.8.md) | 2026-12-05 14:45:21 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-uk.7][1] | Cite existing PROPOSED FOLLOW-UP for the editor CPU perf flake | 1 |
| read-by | [agent:bob-cli-uk.8][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.7/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-uk.8/README.md

<!-- sase:referenced-by:end -->
