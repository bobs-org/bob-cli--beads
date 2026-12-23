# Bead: bob-cli-133.1.1 — Fix sase-core completion after a directive value and quiet recipe prose

[Bead Pages](../README.md) / [bob-cli-133.1](bob-cli-133.1.md) / bob-cli-133.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-133--review](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-133.md) · **Assignee:** `bob-cli-133.1.1` · **Size:** small
**Created:** 2026-12-22 12:06:51 EST · **Closed:** 2026-12-22 12:41:06 EST
**Plan:** [202612/recipe\_completion.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/recipe_completion.md)

## Description

server-context: In gh:sase-org/sase-core, stop a colon directive from claiming the caret after its value ends, apply the existing directive left-boundary rule to completion, and return no file-history or snippet rows for automatic requests in bob_block recipe documents. Cover both client URI forms.

## Notes

[2026-12-22T17:40:54Z · bob-cli-133.1.1] PROPOSED FOLLOW-UP: Nested checkouts inherit the bob-cli clippy.toml — a repo opened with sase repo open lives under the bob-cli workspace, and clippy searches parent directories for its config, so sase-core `sase tool run check` fails there on disallowed std::env::set_var/remove_var in catalog_cache.rs and macro_catalog/tests/snippets.rs, files this phase did not touch. sase-core has no clippy config, so its CI does not see this. Workaround used: CLIPPY_CONF_DIR=<empty dir outside the workspace> sase tool run check.

[2026-12-22T17:41:06Z · bob-cli-133.1.1] sase-core: a colon directive no longer claims the caret past its value; directive completion needs the existing left boundary (unspaced alternation branches still work); automatic requests in bob_block documents return no file-history or snippet rows. Full gate passed (sase tool run 46b6bd88133d5d5cbbb5836f61f54088, 8409 Rust tests, 140 script tests) with CLIPPY_CONF_DIR set to an empty dir so the parent bob-cli clippy.toml did not apply. JSON-RPC probe of installed 0.46.14 vs the new build, same results on both URI forms: "%m:opal #p" 0 -> 10 rows (same count as "#p"), "%m:opal #" 0 -> 111; automatic "note:", "a,", "fix (" 205 -> 0, "fix (a" 26 -> 0, "50%" 56 -> 0; invoked prose requests still return rows. By the canonical text-block rule "%m:[[a b]] #p" is still one open value, since ]] closes only before , ) } | or line end. No installs, version, changelog or revision pin changes.

## Dependencies

- **Blocks:** [bob-cli-133.1.7](bob-cli-133.1.7.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-133.1.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.1/README.md) | [bob-cli-133.1.1](bob-cli-133.1.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-133.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:bob-cli-133.1.2][2] | Check whether the preceding contract phase landed and what it recorded | 1 |
| read-by | [agent:bob-cli-133.1.7][3] | Check sibling phase notes and landed work | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.1/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.2/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-133.1.7/README.md

<!-- sase:referenced-by:end -->
