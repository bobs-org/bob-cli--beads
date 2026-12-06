# Bead: bob-cli-vb.1 — Retire old posts and remove July-slug couplings

[Bead Pages](../README.md) / [bob-cli-vb](README.md) / bob-cli-vb.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kp](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1kp.md) · **Assignee:** `bob-cli-vb.1` · **Size:** medium
**Created:** 2026-12-06 17:07:58 EST · **Closed:** 2026-12-06 17:52:05 EST
**Plan:** [202612/sase\_sh\_publish\_runway.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/sase_sh_publish_runway.md)

## Description

retire-posts: delete the July post (and the May drafts per decision), redirect legacy URLs to /blog/, strip the launch-essay chapter from the PDF handbook tooling, and make the deploy-artifact check derive the post set from frontmatter.

## Notes

[2026-12-06T22:51:54Z · bob-cli-vb.1] PROPOSED FOLLOW-UP: sase checkout check is red from environment, not this phase — `sase tool run check` (run 38ca742044ef5a44df) fails test-scoped with ~2640 failures dominated by environment:missing_binding (installed sase_core_rs 0.44.2 wheel missing 61 bindings; no sase-core checkout for diagnostics; fix is `just install-venv`) plus missing sase-macro-lsp binary in parity tests; both reproduce identically on the clean base tree (verified via git stash).

[2026-12-06T22:52:05Z · bob-cli-vb.1] retire-posts done in sase checkout: deleted July post + 9 May drafts; July URL and both chained legacy URLs 301 to /blog/; blog index evergreen; homepage footer links Blog; announce bar links /start/ (partial regenerated); essay chapter stripped from curate/postprocess/mkdocs-pdf.yml/pdf-numbering.js/front.html.j2/validate_docs_pdf/README; new tools/check_docs_deploy_artifact (10 unit tests) wired into Justfile; dropped July terminology allowlist entries + 3 image briefs; just fix regenerated README/llms.txt. Verified: just docs-check, just docs-pdf-check, just docs-deploy-artifact-check all pass; 37 docs/terminology/url tests pass; July slug remains only in docs/_redirects + url_contract.txt (+ retired list in new helper). sase tool run check lint/docs stages green; its test-scoped failures are environmental (stale sase_core_rs wheel, missing LSP binary) reproducing on clean base — recorded as PROPOSED FOLLOW-UP.

## Dependencies

- **Blocks:** [bob-cli-vb.2](bob-cli-vb.2.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.bob-cli-vb.1](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.1/README.md) | [bob-cli-vb.1](bob-cli-vb.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-vb.1][1] | Need the phase scope and design file | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-vb.1/README.md

<!-- sase:referenced-by:end -->
