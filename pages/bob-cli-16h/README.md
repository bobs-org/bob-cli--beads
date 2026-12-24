# Bead: bob-cli-16h — decisions:keep-notes-launch-one-agent shows only half its summary, because YAML cuts it at #sase

[Bead Pages](../README.md) / bob-cli-16h

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.bob-cli-15x.plan--code](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.apollo.research.bob-cli-15x.plan.md) · **Size:** xsmall
**Created:** 2026-12-24 17:50:08 EST

## Description

`sase memory read roster:decisions` lists **Keep Notes Launch One Agent** as only "A Google Keep note whose tags". The same broken line is on the published page `docs/develop/decisions.md`.

The `summary:` in that record's frontmatter is an unquoted YAML value with ` #sase` in it. YAML starts a comment at ` #`, so the rest of the sentence is dropped. It is the only summary, keyword, or description under `sase/memory/` with this problem.

Found while recording `decisions:double-hash-launches-a-keep-note` for `bob-cli-15x`. That plan left the old record's text alone, so the summary was not touched. The new record's summary uses a `>-` block and is shown in full.

---

\## Memory update

- **Path:** `decisions/keep-notes-launch-one-agent.md`

Make the `summary:` a `>-` block (or quote it), so that the whole sentence is shown. Change nothing else in the record: it is accepted, and `decisions:double-hash-launches-a-keep-note` already supersedes the part about `#sase`. Then run `sase memory init` and `just docs-gen`.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-16h: decisions:keep-notes-launch-one-agent shows only half its summary, because YAML cuts it at #sase [open]"]
```
