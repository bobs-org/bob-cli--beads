# Bead: bob-cli-vb.3 — Fail-closed vault-to-post converter and recipes

[Bead Pages](../README.md) / [bob-cli-vb](README.md) / bob-cli-vb.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.3` · **Size:** medium
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 20:23:51 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

## Description

blog-import: add tools/blog_import, a deterministic converter with a word-token invariant and hard gates; add the blog-preview and blog-publish recipes; add a CI fixture check that builds a converted fixture post strictly.

## Notes

[2026-12-07T01:23:16Z · bob-cli-vb.3] PROPOSED FOLLOW-UP: tests/test_commit_workflow_publication_outcomes.py::test_publication_without_target_warns_but_keeps_primary_successful fails on the clean sase master tree (local-command trust skip message vs "skipped for repository"); possible owner bob-cli-jn

[2026-12-07T01:23:32Z · bob-cli-vb.3] PROPOSED FOLLOW-UP: tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads failed once in scoped check (leftover FinalizerInventoryWorkerResult) then passed on the clean tree; treat as flake

[2026-12-07T01:23:51Z · bob-cli-vb.3] Converter, recipes, and CI fixture check landed. 42 tests in test_blog_import.py and test_docs_deploy_artifact.py passed; just blog-fixture-check passed; just blog-preview tests/fixtures/blog_import/essay.md --build-only left the sase tree unchanged besides this phase's files. sase tool run check e4ac5f4e5eae01a77c8c0cd24188c093: lint, docs (including fixture-check), and SASE validation passed. Two NEW scoped failures are out of scope: publication-without-target reproduces on clean master (possible owner bob-cli-jn); TUI warmup GC failed once then passed on clean tree (flake). Recorded as PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [bob-cli-vb.2](bob-cli-vb.2.md) ✓ · ⧖ 2026-12-06
- **Blocks:** [bob-cli-vb.4](bob-cli-vb.4.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.3](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.3/README.md) | [bob-cli-vb.3](bob-cli-vb.3.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vb.3][1] | Need the phase scope and design file | 5 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.3/README.md

<!-- sase:referenced-by:end -->
