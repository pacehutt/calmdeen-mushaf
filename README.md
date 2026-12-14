# CalmDeen Mushaf packs

Page data for the Mushaf (the page view) of the CalmDeen app. The app ships
with the Madinah print. Any other print is downloaded from here the first
time a reader chooses it, so it adds nothing to the install.

## What a pack is

Two files for each print, named by the print's id:

- `<id>.db`: SQLite, which words stand on which line of which page
- `<id>.ttf`: the font the print is set in

The app reads them through jsDelivr
(`https://cdn.jsdelivr.net/gh/pacehutt/calmdeen-mushaf@<tag>/<file>`) and
falls back to this repository. Every published pack is tagged, and the files
of a tag never change.

## Packs

None published yet.

## Sources and credit

Packs are built from the [Quranic Universal Library](https://qul.tarteel.ai)
by Tarteel: its mushaf layouts, word-by-word scripts and fonts, with thanks
to the people who made them. The files remain the work of their authors;
nothing here is relicensed.
