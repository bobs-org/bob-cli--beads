# Bead: bob-cli-1k — Two old\_lib PDFs exceed GitHub's 100 MiB limit and have no off-site copy

[Bead Pages](../README.md) / bob-cli-1k

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-1e.land](https://github.com/bobs-org/bob-cli--agents/blob/main/sessions/bbugyi200.athena.bob-cli-1e.land.md) · **Size:** medium
**Created:** 2026-08-27 09:17:54 EDT · **Closed:** 2026-09-18 12:13:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-1g][1] | Same durability concern from the other direction: 1g covers vault files Git ignores by extension, 1k covers vault files Git cannot hold at all. A single off-site-backup decision could resolve both. |
| related | [bead:bob-cli-1q][2] | The two old_lib PDFs over GitHub's 100 MiB limit are the hard edge of this policy question; the policy should subsume them or say they stay out of band. |
| related | [bead:bob-cli-mh][3] | Same vault-sync 95 MiB / GitHub 100 MiB limit; 1k was oversize old_lib PDFs, this is the capture-time path that can create new ones |

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1g/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-1q/README.md
[3]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-mh/README.md

<!-- sase:links:end -->

## Description

Two vault attachments cannot be pushed to `git@github.com:bobs-org/bob.git`
because GitHub hard-rejects any push containing a file over 100 MiB
(104,857,600 bytes) and this repo does not use Git LFS:

| file | bytes | MiB |
| ---- | ----- | --- |
| `old_lib/docs/vim_help_netrw.pdf` | 145,418,448 | 138.7 |
| `old_lib/docs/nvim_help_lua_intro.pdf` | 143,194,353 | 136.6 |

They arrived on athena during the bob-cli-1e landing: they were part of the 40
MacBook-only `old_lib` files (all >5 MB, so Obsidian Sync Standard never uploaded
them) that were rsynced to athena per the user's Q3 decision. Vault commit
aedc9f5 tracks the other 38 (591 MB) and adds an explicit `.gitignore` stanza
excluding these two, so the push succeeds.

Current copies: `/home/bryan/bob/old_lib/docs/` (athena),
`/home/bryan/var/backups/bob-old-lib-20260827/docs/` (athena), and the MacBook.
That is three copies but only two machines and **zero off-site** — every other
vault file has GitHub as its off-site copy.

Also note two files that do push but exceed GitHub's 50 MiB warning threshold:
`old_lib/books/adtech_book.pdf` (86.5 MiB) and
`old_lib/blogs/goog_multi_agent_patterns.pdf` (56.2 MiB). The vault `.git` is now
~1.34 GB, past GitHub's 1 GB recommended size.

Remediation is a choice, not a mechanical fix: enable Git LFS for the vault repo,
push these two to a separate object store, or re-render them (145 MB for a Vim
help page is almost certainly an unoptimised print-to-PDF and may compress by an
order of magnitude).

---

\## Bug

- **Location:** `/home/bryan/bob/.gitignore, old_lib/docs/vim_help_netrw.pdf, old_lib/docs/nvim_help_lua_intro.pdf`

\```bash
cd /home/bryan/bob
git check-ignore -v old_lib/docs/vim_help_netrw.pdf
\# .gitignore:<n>:old_lib/docs/vim_help_netrw.pdf  (added by commit aedc9f5)

stat -c '%s %n' old_lib/docs/vim_help_netrw.pdf old_lib/docs/nvim_help_lua_intro.pdf
\# 145418448 / 143194353 -- both > 104857600 (GitHub's 100 MiB hard limit)

git lfs env    # "git: 'lfs' is not a git command" -- LFS is not available
\```
Un-ignoring either file and pushing produces GitHub's
`remote: error: File ... is 138.70 MB; this exceeds GitHub's file size limit of
100.00 MB` pre-receive rejection.


283 MB of vault content has copies on only two machines and none off-site, while every other vault file is backed by GitHub. Loss of athena plus the MacBook loses both files outright.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1k: Two old_lib PDFs exceed GitHub's 100 MiB limit and have no off-site copy [closed]"]
```
