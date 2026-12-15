# Bead: bob-cli-4g — Adopt the shared ledger-tools harness in footer and mark tests

[Bead Pages](../README.md) / bob-cli-4g

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-4f.land` · **Size:** small
**Created:** 2026-10-04 23:08:46 EDT

## Description

Proposed by bob-cli-4f.3 note #1 while splitting freshness tests. Evidence at bob-plugins b662018: scripts/ledger-tools-harness.cjs:9-73 and scripts/test-ledger-tools-freshness-footer.cjs:7-71 plus scripts/test-ledger-tools-freshness-mark.cjs:10-74 declare the same TestMarkdownView, TestPlugin, TestNotice and Obsidian/CodeMirror Module._load hook; D, CFG and sRow are duplicated too. Root cause is pre-existing per-file boilerplate from before the shared harness existed. Scope only these two compatible siblings: import shared stubs/plugin/helpers and equivalent fixtures from ledger-tools-harness.cjs, retaining suite-specific helpers and helper destructures. Preserve every test name, callback, option and assertion. Do not migrate freshness-mark-surfaces or other specialized stubs. Verify each file standalone, npm test, npm run build:check, npm run validate, <=1000-line hand-edited files, and run bob plugins sync from the opened linked checkout. Landing baseline: npm test 1809/1809, all six plugins validate, shared harness 345 lines. Duplicate searches and last-week task sweep found no equivalent task; active epics 28/3j are unrelated and 4f explicitly excludes this work. Small because identical loader boilerplate has a precise replacement and only two bounded files need edits.

---

\## Feature proposal

Replace the duplicated loader stubs and equivalent fixtures in test-ledger-tools-freshness-footer.cjs and test-ledger-tools-freshness-mark.cjs with imports from ledger-tools-harness.cjs while preserving specialized helpers and all test behavior.

The accepted bob-cli-4f plan explicitly excludes migrating sibling test files; their boilerplate predates this epic. This is a separate maintainability refactor with no remaining epic behavior or parity defect.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-4g: Adopt the shared ledger-tools harness in footer and mark tests [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:bob-cli-4f.land][1] | Review the bounded follow-up scope and typed fields before marking it ready | 1 |
| read-by | [agent:bob-cli-56.land][2] | Check whether this task already covers plugins sync from a linked worktree | 1 |
| read-by | [agent:bob-cli-an.6.land][3] | Lander bob-cli-an.6 obsolescence sweep | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-4f.land/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-56.land/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-an.6.land.md

<!-- sase:referenced-by:end -->
