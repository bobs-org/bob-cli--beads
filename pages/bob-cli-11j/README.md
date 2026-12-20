# Bead: bob-cli-11j — SASE macro terminology test flags the %xprompts\_enabled literal in tests/test\_directive\_edit.py

[Bead Pages](../README.md) / bob-cli-11j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11d.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11d.land/README.md) · **Size:** small
**Created:** 2026-12-20 15:17:59 EST

## Description

Proposed by bob-cli-11d.3 (note #3, PROPOSED FOLLOW-UP) and triaged by the bob-cli-11d land agent.

In the sase repo, `test_macro_string_literals_avoid_xprompt_terms` fails on clean master 31a0164cc4 and in check 7a03342851f7fb0e9fd426a6a78bfc90. A clean rerun with `--showlocals` pins the offending literal to `%xprompts_enabled:false` in `tests/test_directive_edit.py`. Rename the literal to the current macro terminology, or justify an allowlist entry, then rerun the terminology test and the directive-edit tests.

---

\## CI failure

- **Node:** `tests/_macro_terminology_strings.py::test_macro_string_literals_avoid_xprompt_terms (sase repo)`

Static string scan; fails identically on clean sase master 31a0164cc4 and on every rerun, pinned to the %xprompts_enabled:false literal at tests/test_directive_edit.py:302

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-11j: SASE macro terminology test flags the %xprompts_enabled literal in tests/test_directive_edit.py [open]"]
```
