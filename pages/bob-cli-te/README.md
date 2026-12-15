# Bead: bob-cli-te — Keep just install-all working when bob-mac-capture master goes red

[Bead Pages](../README.md) / bob-cli-te

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ja](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.1ja.md) · **Assignee:** `bob-cli-te.land`
**Created:** 2026-12-02 18:09:03 EST · **Closed:** 2026-12-02 18:13:28 EST
**Plan:** [202612/mac\_capture\_red\_master\_install.md](https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_capture_red_master_install.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/mac_capture_red_master_install.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/bobs-org/bob-cli--plans/blob/main/202612/mac_capture_red_master_install.md

<!-- sase:links:end -->

## Description

bob-mac-capture master is green again on exact-SHA macOS CI, so its install gates run, and just install-all never spends a build on a bob-mac-capture SHA whose CI Build already failed.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [bob-cli-te.1](bob-cli-te.1.md) | Return bob-mac-capture master's exact-SHA macOS CI to green | ✓ closed | medium | 2026-12-02 | 0 | 0 |
| [bob-cli-te.2](bob-cli-te.2.md) | install-all consults bob-mac-capture's exact-SHA CI before building | ✓ closed | medium | 2026-12-02 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-te: Keep just install-all working when bob-mac-capture master goes red [closed]"]
    n1["bob-cli-te.1: Return bob-mac-capture master's exact-SHA macOS CI to green [closed]"]
    n2["bob-cli-te.2: install-all consults bob-mac-capture's exact-SHA CI before building [closed]"]
    n0 --> n1
    n0 --> n2
```
