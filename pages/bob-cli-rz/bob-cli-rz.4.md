# Bead: bob-cli-rz.4 — Chezmoi defaults, real-Obsidian acceptance, and memory

[Bead Pages](../README.md) / [bob-cli-rz](README.md) / bob-cli-rz.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1hs](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1hs.md) · **Assignee:** `bob-cli-rz.4` · **Size:** medium
**Created:** 2026-11-29 06:21:05 EST
**Plan:** [202611/cabinet\_count\_thresholds.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202611/cabinet_count_thresholds.md)

## Description

rollout: writes the considered `cabinets:` block to the chezmoi bob config and applies it. Checks that bob-cli still loads the config. Extends the real-Obsidian cabinets e2e and reviews screenshots of the named vault notes. Applies only the accepted memory decisions, then regenerates the bob-cli glossary and decisions docs and deploys the plugins.

## Dependencies

- **Depends on:** [bob-cli-rz.3](bob-cli-rz.3.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-rz.4](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.4.md) | [bob-cli-rz.4](bob-cli-rz.4.md) | 9 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| bob-cli | [`830c83f`](https://github.com/bobs-org/bob-cli/commit/830c83f2ee149234f89b6e0d59283252de775bc8) | docs(cabinets): document count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:01 EST |
| bob-plugins | [`bob-plugins@ae195eb`](https://github.com/bobs-org/bob-plugins/commit/ae195eb574101820c9b7e09fe5b09b84edc917fd) | test(cabinets): cover count-based Obsidian rollout | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:24 EST |
| chezmoi | [`chezmoi@c43a3d3`](https://github.com/bbugyi200/dotfiles/commit/c43a3d3cae100e8e2d25b212151806d0f12b6e7f) | feat(config): set count-based cabinet defaults | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:23:49 EST |
| bob-plugins | [`bob-plugins@2c6c83a`](https://github.com/bobs-org/bob-plugins/commit/2c6c83aa6fb692c061680898488a61ba17ad2615) | fix(cabinets): repaint prose cabinet after plugin reload | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 08:54:50 EST |
| bob-cli | [`ce12084`](https://github.com/bobs-org/bob-cli/commit/ce120843e45ceb0c4e6f9a9951540194f43011c5) | docs(glossary): clarify Prose cabinet keyboard behavior | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:13 EST |
| bob-plugins | [`bob-plugins@32ad914`](https://github.com/bobs-org/bob-plugins/commit/32ad9141b09a9c84d3bbd1cd8a5edc60a6b776d5) | docs(plugins): refresh generated plugin inventory | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:14:34 EST |
| bob-plugins | [`bob-plugins@f47816b`](https://github.com/bobs-org/bob-plugins/commit/f47816b1f0c24573612c7cc7ddf259613e069a26) | fix(cabinets): restore derived cards and heading navigation | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 09:45:29 EST |
| bob-plugins | [`bob-plugins@65c9b9a`](https://github.com/bobs-org/bob-plugins/commit/65c9b9a56cb698ea1c1f7f14b9f1ece48b892156) | test(cabinets): harden real Obsidian acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:15:42 EST |
| bob-plugins | [`bob-plugins@3ff1bbe`](https://github.com/bobs-org/bob-plugins/commit/3ff1bbe8ab0053e9f21c018de32c8c3abee90fe4) | fix(cabinets): recover prose mounts and harden acceptance probes | [bob-cli-rz.4](bob-cli-rz.4.md) | 2026-11-29 10:49:52 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-rz.4--1][1] | Need current phase scope, notes, and design before continuing acceptance fixes | 2 |
| read-by | [agent:bob-cli-rz.4--2][1] | Continue the assigned Cabinets rollout and verify its completion scope | 1 |
| read-by | [agent:bob-cli-rz.4--3][1] | Review the assigned Cabinets rollout scope and verified completion criteria | 1 |
| read-by | [agent:bob-cli-rz.4--4][1] | Need current assigned Cabinets phase scope and completion criteria | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-rz.4.md

<!-- sase:referenced-by:end -->
