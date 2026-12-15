# Bead: bob-cli-uu — docs/highlights-create.md shows bare vault-stem bob ref create examples that fail

[Bead Pages](../README.md) / bob-cli-uu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.bob-cli-uk.land` · **Size:** small
**Created:** 2026-12-06 07:51:16 EST

## Description

`docs/highlights-create.md` (album editions and track editions sections) documents
`bob ref create sase_blog_zettel -d` and
`bob ref create sase_blog_zettel/tracks/section/what -d`. But
`src/native/highlights_ref/target.rs` `resolve_local_target` only accepts an existing
filesystem path, so bare vault stems fail with "TARGET does not exist or is not a file".
The `.md` forms (`bob ref create sase_blog_zettel.md -d`) succeed. Either resolve
vault-relative stems against BOB_DIR, or fix the examples to use `.md` paths.

Found by bob-cli-uk.10 (note #6) while proving `bob ref create` after the album-choice
backfill. The examples came from 4a36fbfe (bob-cli-ts.5).

---

\## Bug

- **Location:** `docs/highlights-create.md album/track edition examples; src/native/highlights_ref/target.rs resolve_local_target`

From any cwd with BOB_DIR=~/bob run 'bob ref create sase_blog_zettel -d' and it fails with 'TARGET does not exist or is not a file'; 'bob ref create ~/bob/sase_blog_zettel.md -d' succeeds.

Anyone copying the documented album or track edition commands hits an error and has to guess the .md path form.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-uu: docs/highlights-create.md shows bare vault-stem bob ref create examples that fail [ready]"]
```
