# Bead: bob-cli-12l — Two merge labels that move tasks both ways between two notes are refused with an internal write-order message

[Bead Pages](../README.md) / bob-cli-12l

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.bob-cli-11x.8.1.land](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.bob-cli-11x.8.1.land/README.md) · **Size:** large
**Created:** 2026-12-22 05:45:54 EST

## Description

\## Bug

- **Location:** ``src/native/capture/batch.rs` `stable_move_write_order`
`

With `relations.merge_labels: ["merged into"]`, and open tasks `^bank` in `home.md` and
`^x` in `bob.md`, run:

\```sh
bob capture -- 'A @bob^a ~~home:bank|"merged into"

B @home^b ~~bob:x|"merged into"'
\```

It exits 1 with `capture move write ordering contains a cycle` and writes nothing. Each
merge works alone. Root cause: a move must write its destination note before its source
note, so one move from `home` to `bob` and one from `bob` to `home` have no valid order.
The build before epic bob-cli-11x.8.1 (57ac0b61b) behaves the same.


The capture is refused safely, but the message names an internal rule and has no error
code. Someone who reads it cannot tell that saving the two merges as separate captures
works. Either write both notes safely in one commit, or refuse with a coded message that
names the two items and that fix.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-12l: Two merge labels that move tasks both ways between two notes are refused with an internal write-order message [open]"]
```
