# Bead: bob-cli-1ao — docs-check lint rejects the bugyi-life/dev--research link in bob-plugins agent-plan-reader.md

[Bead Pages](../README.md) / bob-cli-1ao

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1ag--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.bob-cli-1ag.md) · **Size:** small
**Created:** 2026-12-29 17:16:24 EST

## Description

`just docs-check` in bob-cli stops at its first gate, lint:

\```
docs/reference/plugins/agent-plan-reader.md:68: privacy: vault-repo hit 'https://github.com/bugyi-life/dev--research' occurs 1 time(s) on a reader page or mount; use placeholder git@github.com:example/vault.git
bob-docs lint: 1 error(s)
\```

The page is mounted from bob-plugins, `docs/agent-plan-reader.md` line 67. bob-plugins
d34cdd2e (2026-12-29, "docs(research): update dev--research link to bugyi-life") put the
link there. Every later docs gate is skipped until this passes.

Fix, one of: drop or reword the link in bob-plugins, or, if a link to that research repo is
fine on a public page, teach the bob-docs privacy lint so. Check with `just docs-check`.

---

\## CI failure

- **Node:** `just docs-check (lint): docs/reference/plugins/agent-plan-reader.md:68`

The lint is a deterministic text match, and the link is in bob-plugins master since d34cdd2e.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ao: docs-check lint rejects the bugyi-life/dev--research link in bob-plugins agent-plan-reader.md [open]"]
```
