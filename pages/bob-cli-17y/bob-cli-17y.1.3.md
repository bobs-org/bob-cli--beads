# Bead: bob-cli-17y.1.3 — Configured recipes and the pure composer

[Bead Pages](../README.md) / [bob-cli-17y.1](bob-cli-17y.1.md) / bob-cli-17y.1.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-17y--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.md) · **Assignee:** `bob-cli-17y.1.3` · **Size:** medium
**Created:** 2026-12-26 13:23:44 EST
**Plan:** [202612/task\_card\_agent\_stage.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/task_card_agent_stage.md)

## Description

recipe_model: read recipes, extras and models from shared Bob config, and build the pure parse and compose rules with property tests; ship Bryan's config.

## Notes

[2026-12-26T18:57:08Z · bob-cli-17y.1.3] PROPOSED FOLLOW-UP: decide what a workflow switch does to a framed swarm recipe — 35 of 170 saved recipes read `#research_swarm(…):: text`. As the plan says, composeAgentRecipe keeps the `::`, but SASE reports too_many_args for `#plan::` and `#if_so_plan::` because those macros take no text, so the recipe check must block it. Do is refused on these recipes, since its `::` would have nothing to hold on to. Dropping the `::` when the new workflow takes no text would make both switches work.

[2026-12-26T18:57:14Z · bob-cli-17y.1.3] PROPOSED FOLLOW-UP: bob-cli docs/develop/decisions.md is stale on clean master d345828de — npm run docs:check in bob-plugins stops at "generated drift" (run just docs-gen), so later docs gates do not run. Not caused by this phase; the bob-plugins inventory check passes.

[2026-12-26T18:57:19Z · bob-cli-17y.1.3] For the compose phase: taskCardAgentRecipeCatalog(options) returns { recipes, extras, models, defaultId, issues }. readAgentRecipe(text, catalog) returns choices, plain (false means add the As written row), and locked (the reason other choices are off). composeAgentRecipe(base, { workflow, extras, model }, catalog, { eol }) returns { ok, text, edits, changed, message }; pass the note line ending as eol. taskCardAgentBlockWrite and taskCardAgentBlockEdit take (contents, { line, rawLine }, { text, machine }). Without a row marked default the first recipe is the default, so the built-in default is Do.

## Dependencies

- **Blocks:** [bob-cli-17y.1.4](bob-cli-17y.1.4.md) ◐ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-17y.1.3](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-17y.1.3.md) | [bob-cli-17y.1.3](bob-cli-17y.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-plugins | [`bob-plugins@532a4b7`](https://github.com/bobs-org/bob-plugins/commit/532a4b7f78adf8e359572981dcb991d051bd8688) | feat(bob-navigation-hotkeys): read agent recipes from config and compose them | [bob-cli-17y.1.3](bob-cli-17y.1.3.md) | 2026-12-26 13:58:29 EST |
| chezmoi | [`chezmoi@338581b`](https://github.com/bbugyi200/dotfiles/commit/338581b9c2b298dd203c3033c83ccebc378bd3f8) | feat(bob): add agent recipes, extras and a model for the Task Card | [bob-cli-17y.1.3](bob-cli-17y.1.3.md) | 2026-12-26 13:59:06 EST |
