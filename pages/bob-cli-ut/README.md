# Bead: bob-cli-ut — Album span writer refuses indentless block sequences such as record.legacy

[Bead Pages](../README.md) / bob-cli-ut

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uk.land` · **Size:** small
**Created:** 2026-12-06 07:51:08 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-uk][1] | Found during the uk.10 vault backfill; that phase re-indented eat/podcasts legacy lists as a workaround |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-uk/README.md

<!-- sase:links:end -->

## Description

`bob albums update eat` and `bob albums update podcasts` refused with `unsupported_yaml`
"a block mapping line has no unambiguous key span" because the album notes stored
`record.legacy:` as an indentless block sequence:

\```yaml
  legacy:
  - lid
\```

That is valid YAML, and serde_yaml itself emits this style, but `block_entries` in
`src/native/albums/update/spans.rs:470` treats the `- ` line at the mapping's indent as a
mapping line with no key. The same pattern lives in `src/native/bank/config_spans.rs:849`.
The span writer should treat `- ` lines at mapping indent, after a key with an empty value,
as that key's sequence value.

Found by bob-cli-uk.10 (note #4) during the album-choice description backfill. It worked
around the problem by re-indenting both lists in the vault (vault commit 6df0790ed;
fingerprints and parsed legacy values unchanged), so the live vault no longer
reproduces it. Repro: a scratch album whose frontmatter has `record:\n  legacy:\n  - lid`,
then any `bob albums update <stem>` op.

---

\## Bug

- **Location:** `src/native/albums/update/spans.rs:470 block_entries (same pattern in src/native/bank/config_spans.rs:849)`

Scratch album with frontmatter record: then '  legacy:' then '  - lid' (dash at the mapping indent); run any bob albums update op; it refuses unsupported_yaml 'a block mapping line has no unambiguous key span'.

bob albums update refuses the whole album, so Schema Card edits and scripted envelopes fail until someone hand-reindents the list.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-ut: Album span writer refuses indentless block sequences such as record.legacy [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Record current statuses for the independent top-ten recommendation | 2 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md

<!-- sase:referenced-by:end -->
