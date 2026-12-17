# Bead: bob-cli-10i — GitHub-permalink fallback for local code and data link targets bob cannot carry

[Bead Pages](../README.md) / bob-cli-10i

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-10a.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-10a.land/README.md) · **Size:** large
**Created:** 2026-12-17 00:30:14 EST

## Description

\## Feature proposal

Proposed by the bob-cli-10a plan's 'Follow-ups (not in this epic)' list; triaged by the bob-cli-10a land agent. For a link target that falls to rung 6 with reason 'unsupported file type' (for example src/x.rs, data.csv) and whose source has code.json source.repo (remote, path, commit; added by bob-cli-10a.2), bake https://github.com/<owner>/<repo>/blob/<commit>/<repo-relative path>[#L<n>] instead of plain text. Only do it when the commit is reachable on the remote (otherwise the link 404s), and keep the post-render gate and the files[] record honest (a new kind or a reason on the record). Research measured 26 such links in the existing library.

bob-cli-10a's ladder deliberately prints non-carriable targets as plain text with a warning; publishing links to a remote host is a new rung with its own reachability and privacy questions.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-10i: GitHub-permalink fallback for local code and data link targets bob cannot carry [open]"]
```
