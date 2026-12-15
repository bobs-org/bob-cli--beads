# Bead: bob-cli-y4 — Plugin-run bob commands read a note as empty while Obsidian is saving it

[Bead Pages](../README.md) / bob-cli-y4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-xt.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-xt.land.md) · **Size:** medium
**Created:** 2026-12-14 11:32:20 EST

## Description

Obsidian saves a note in place: it empties the file, then writes the new text. bob-cli-xt.11
measured a 12 ms gap. A bob command that reads in that gap sees an empty note and acts on it.

`src/native/saved_note.rs` (2b25178d) fixes this by believing an empty read only once it lasts.
Only `bob prose` (except `adopt`) and `bob props show` use it. The other commands that plugins run
on one named note still read the file directly, for example `bob props update` at
src/native/props/cli.rs:756 and :824.

Scope: list the commands the Bob plugins run against one named note, and route each one's first
read of that note through `saved_note`. Whole-vault walks stay as they are. Take care with the
re-read under the write lock: it must still notice a real change, and a note that really is empty
costs up to 150 ms.

Proposed by bob-cli-xt.11 (note #2). The bob-cli-xt land agent reproduced it. The gap is older than
that epic, which only added the helper.

---

\## Bug

- **Location:** `src/native/props/cli.rs:756 and :824, and other single-note commands; helper in src/native/saved_note.rs`

In a scratch vault take the fingerprint from `bob props show post -f json` and write a valid prop.set envelope. Empty post.md, restore its text 30 ms later, and run `bob props update -d -i env.json post` in between. It answers 'frontmatter fingerprint does not match expect' every time. With the file settled the same command prints 'Would update'. `bob props show` run in the same gap waits and succeeds.

A keystroke that makes a plugin save and then call bob can be refused for no visible reason. It fails loudly and writes nothing, so it costs a retry, not data.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-y4: Plugin-run bob commands read a note as empty while Obsidian is saving it [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6v.cdx][1] | Check the save race affecting preview and write reliability | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6v.cdx/README.md

<!-- sase:referenced-by:end -->
