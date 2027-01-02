# Bead: bob-cli-1ca — Apollo's compile queue starts bob\_cli builds with too little free memory, so they get killed

[Bead Pages](../README.md) / bob-cli-1ca

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.bob-cli-1bq.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.apollo.bob-cli-1bq.1.land/README.md) · **Size:** small
**Created:** 2027-01-02 02:18:15 EST

## Description

\## Bug

- **Location:** ``lib/rustc_queue.py` in chezmoi (`~/lib/rustc_queue.py` on apollo), class
`ApolloPolicy`: `metadata_min_bytes = 7 * GIB` and `codegen_min_bytes = 13 * GIB`.
`

Run `sase tool run check` in bob-cli on apollo while another job holds about
10 GB, such as the sase pytest suite. Three runs in a row failed on 2027-01-02:

| Run | Step | Peak of one process | Free when it was queued |
| --- | --- | --- | --- |
| a51707ea37b168790c0e6d72aa7f5c03 | clippy, library tests | 9.1 GiB | not logged |
| 6884ebcc2551f7b7c6461a0a5f9bd499 | clippy, library tests | not read | 3 to 6 GiB, then it started |
| e7797a7d8724d0e9fcdb3be87528eb3b (another agent) | compile, library tests | 11.1 GiB | 10 to 11 GiB, then it started |

Each ends with `could not compile bob-obsidian (lib test)` and
`signal: 15, SIGTERM`, with no compiler error. The sender is most likely
`earlyoom`. It runs on apollo with `-m 5,3`, so it acts when less than about
1.6 GiB is free, and `--prefer` names `rustc` and `clippy-driver`. Its log needs
root, so that part is not confirmed.

Clippy on the library tests now needs about 9.2 GiB, which is more than the
7 GiB it waits for. A compile that peaks at 11.1 GiB leaves almost nothing of
13 GiB once `earlyoom`'s limit is counted.

Workaround, per run: `APOLLO_RUSTC_METADATA_MIN_BYTES=12884901888` and
`APOLLO_RUSTC_CODEGEN_MIN_BYTES=16106127360`.


A check dies 10 to 40 minutes in, and its verdict is "undetermined". Agents can
read that as a code failure, or rerun it into the same wall. Raising both floors
makes the compile wait instead. Read the new numbers from `DEMAND` in
`sase tool show`, because the crate keeps growing.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-1ca: Apollo's compile queue starts bob_cli builds with too little free memory, so they get killed [open]"]
```
