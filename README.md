# CalmDeen Mushaf packs

Page data for the Mushaf (the page view) of the CalmDeen app. The app ships
with the Madinah print. Any other print is downloaded from here the first
time a reader chooses it, so it adds nothing to the install.

## What a pack is

Files named by the print's id:

- `<id>.db`: SQLite, which words stand on which line of which page
- `<id>.ttf`: the font the print is set in, unless the app carries that
  font already

The app reads them through jsDelivr
(`https://cdn.jsdelivr.net/gh/pacehutt/calmdeen-mushaf@<tag>/<file>`) and
falls back to this repository. Every published pack is tagged, and the files
of a tag never change.

## Packs

### `indopak-15`: the 15-line print of South Asia (tag `indopak-15-v1`)

610 pages, 15 lines a page.

| File | Bytes | SHA-256 |
|---|---|---|
| `indopak-15.db` | 3432448 | `ddb17dd69fd26dfd8f20b38d37236825174640270f6ba9b072ee59af27b097f2` |

- Pages and lines: "Indopak 15 lines layout (Qudratullah)", from QUL.
- Words: "QPC Nastaleeq script - Word by Word", from QUL.
- Drawn in the Nastaleeq font of the King Fahd Glorious Quran Printing
  Complex (KFGQPC Nastaleeq). The font ships with the app and is not in
  this repository; the width of every word in the database was measured
  in it.

## Sources and credit

Packs are built from the [Quranic Universal Library](https://qul.tarteel.ai)
by Tarteel: its mushaf layouts, word-by-word scripts and fonts, with thanks
to the people who made them. The files remain the work of their authors;
nothing here is relicensed.
