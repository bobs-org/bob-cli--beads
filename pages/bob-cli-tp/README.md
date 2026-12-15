# Bead: bob-cli-tp — Bob Mac Capture never shows the Gap Note card: CaptureGapNoteBead requires 'running', which bob omits when false

[Bead Pages](../README.md) / bob-cli-tp

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1je](https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.1je/README.md) · **Size:** small
**Created:** 2026-12-03 08:13:10 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:bob-cli-t2][1] | Closed Gap Notes epic whose Mac phase (6671b3aa) introduced the required running field |
| related | [bead:bob-cli-v0][2] | Adjacent defect in the same Gap Note card surface family: the Mac card decode bug that silently dropped offers; both motivated the all-gaps-in-section inventory research |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-t2/README.md
[2]: https://github.com/bobs-org/bob-cli--beads/blob/main/pages/bob-cli-v0/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `bob-mac-capture Sources/CaptureCore/GapNoteModels.swift CaptureGapNoteBead.running (decoded via try? at Sources/CaptureCore/CaptureModels.swift:6418)`

**Root cause.** `CaptureGapNoteBead.running` is declared `public let running: Bool` with synthesized `Decodable`, so the key is required. bob serializes `OfferBead.running` with `#[serde(skip_serializing_if = "std::ops::Not::not")]` (`src/native/gap_notes/offer.rs`), omitting it whenever it is false — which is always the case for an offer's `before` bead, and matches both `docs/gap-notes.md`'s example and bob's own `tests/fixtures/gap_notes/vectors.json`. Decoding throws `keyNotFound("running")` at `offer.before`, and `CaptureModels.swift:6418` swallows it: `gapNote = (try? container.decodeIfPresent(CaptureGapNote.self, forKey: .gapNote)) ?? nil`. `presentGapNoteOffer(nil)` returns false and the panel hides as a plain capture.

**Why tests missed it.** `Tests/CaptureCoreTests/GapNoteSessionTests.swift:10` hand-writes `"running":false` on the `before` bead; real bob never sends that.

**Reproduce.**
1. In a scratch vault whose ledger has a closed session ending ≥15 min before now and an untimed placeholder, run `BOB_NOW=… bob capture -b <vault> -f json -- 'x=fix1=!'` — `gap_note.offer` is present, `before`/`after` beads have no `running` key.
2. Decode that `gap_note` object with the structs from `Sources/CaptureCore/GapNoteModels.swift` (`swiftc` on the Mac): `DecodingError.keyNotFound: Key 'running' … Path: offer.before`. Adding `"running":false` to both beads decodes fine.
3. Observed live on 2026-12-03: `x=` captures at ~07:29 and ~08:03 (vault commits 88b8d55a9, 535de629d) each settled a 30m gap; replaying them through bob returns offers `2026-12-03@0655` and `2026-12-03@0730`, yet Mac Capture build 07:38 showed no card.

**Fix.** Give `CaptureGapNoteBead` a custom `init(from:)` that reads `running` with `decodeIfPresent(Bool.self, forKey: .running) ?? false` (keep `name`/`hue` optional). Add a regression test decoding a bob-shaped payload with `running` omitted (e.g. the `docs/gap-notes.md` example or a real `bob capture` golden). Consider logging, not silently discarding, a `gap_note` decode failure so future contract drift surfaces. Gate on macOS CI.


Every Gap Note offer bob can produce carries a `before` bead without `running`, so Bob Mac Capture never shows the post-write Gap Note card — after starts, unplaced `x=` tail records, or late closes. Users get no prompt and no hint (the CLI's dim hint line is not shown in the panel). Obsidian is unaffected (`249x-plugin-gap-note-card-model.js` treats a missing `running` as false).

## Notes

[2026-12-03T13:15:37Z · 1je] Evidence: research report file:explicit:d9730123f75265b319950054 (research:202612/gap_note_prompt_missing_after_x_capture.md) — replayed both 2026-12-03 x= captures through bob (offers present) and decoded them with Mac Capture's own structs via swiftc on the Mac (keyNotFound 'running' at offer.before).

[2026-12-13T01:16:56Z · bob-cli-x9.land] Re-check note from landing bob-cli-x9 (close_stale_beads = no, so this bead stays open). Looks fixed: bob-mac-capture b05e8c2f (2026-12-03) is on master, and CaptureGapNoteBead now reads running with decodeIfPresent(...) ?? false. Re-check: make an x= capture that leaves a gap and confirm the Gap Note card appears in the live panel.

## Lineage

```mermaid
flowchart TD
    n0["bob-cli-tp: Bob Mac Capture never shows the Gap Note card: CaptureGapNoteBead requires 'running', which bob omits when false [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6i.cdx][1] | Independently verify high-impact task-bead bug candidates | 1 |
| read-by | [agent:research.6i.final][2] | Lead researcher: verify status and size for consolidated bug-fix ranking | 2 |
| read-by | [agent:research.6i.grk][3] | Verify highest-impact product-bug task beads against current code | 1 |
| read-by | [agent:research.6i.mus][4] | Review task beads to identify real bugs for ranked epic list | 1 |

[1]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.cdx/README.md
[2]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.final/README.md
[3]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.grk/README.md
[4]: https://github.com/bobs-org/bob-cli--agents/blob/main/agents/bbugyi200.athena.research.6i.mus/README.md

<!-- sase:referenced-by:end -->
