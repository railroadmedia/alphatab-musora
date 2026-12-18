# alphatab-musora

A modified build of [alphaTab](https://github.com/CoderLine/alphaTab) `1.9.0-alpha.1891`, used by
[Musora Harmony](https://github.com/railroadmedia/musora-harmony) to render notation.

This repository is generated. Do not edit it by hand: change `scripts/alphatab-fork/` in musora-harmony and
publish a new version.

## License

alphaTab is licensed under the [Mozilla Public License 2.0](LICENSE). This build is a modification of alphaTab's
published `@coderline/alphatab@1.9.0-alpha.1891` package and is distributed under the same license.

- Upstream source: https://github.com/CoderLine/alphaTab
- Upstream package: https://www.npmjs.com/package/@coderline/alphatab/v/1.9.0-alpha.1891
- Upstream readme: [README.alphaTab.md](README.alphaTab.md)

The modified files are the `dist/` bundles listed below. They are included here in full, unminified as well as
minified, and [`patches/alphatab.patch`](patches/alphatab.patch) holds the exact changes against the upstream
package. Every other file is unchanged from upstream.

Modified files:

- `dist/alphaTab.core.mjs`
- `dist/alphaTab.core.min.mjs`
- `dist/alphaTab.js`
- `dist/alphaTab.min.js`
- `dist/alphaTab.d.ts`

## Installing

Install the tarball from this repository's releases and import `alphatab-musora` where you would import
`@coderline/alphatab`:

```json
"alphatab-musora": "https://github.com/railroadmedia/alphatab-musora/releases/download/v1.9.0-alpha.1891-musora.3/alphatab-musora-1.9.0-alpha.1891-musora.3.tgz"
```

## Changes from upstream

- **`<Clef>P</Clef>` support** — `GpifParser` treated an unrecognized Guitar Pro percussion clef as
  the default (treble), so drum charts rendered with a treble clef. Now mapped to `Clef.Neutral`.
- **`display.barlineSpacingRatio`** (new setting, default `1`) — scales the fixed, duration-less gap
  alphaTab inserts after every barline. That gap made the cursor visibly accelerate crossing
  barlines; lowering the ratio shrinks it.
- **`display.minInterStaffGap`** (new setting, default `0`) — enforces a minimum line-to-line
  distance between staves in a system so a pinned camera doesn't see the lower staff jump between
  rows when per-system content pushes staves apart by different amounts.
- **Accent/articulation placement** — accents, heavy accents, tenuto, and their effect-overflow
  bounds are now kept below the staff for percussion staves / neutral clef, matching standard drum
  notation engraving instead of following normal beam-direction placement.
- **Lyrics on one level** — lyric bands of every voice in a row form one line (alphaTab grouped
  them per voice, so words on a hidden carrier voice sat at a different height from words on the
  notes), and in the vertical layouts every row's lyrics are lowered to the deepest level the notes
  of any row need: all systems are laid out first, rows above that level are finalized again, then
  painted. Lyrics are placed before the other effect bands on their side, so dynamics, pedal marks,
  chord names and brackets move outside the words instead of pushing them. Finalizing a row again
  needs `SlurRegistry.getAllContinuations` to skip ties and slurs that start in a later row, which
  it otherwise draws across the earlier row.
- **Lyric carrier voices** — a secondary voice of rests that carries lyrics (core's invisible
  carrier voice) no longer makes a bar multi-voice (`Bar.isMultiVoice`), and its rests are never
  moved out of the way of other voices (`BarCollisionHelper.applyRestCollisionOffset`). Both used to
  reserve room under the staff for rests that are never drawn.
- **Lower-voice rests below** — a rest in a secondary voice that collides with another voice is
  moved below it. alphaTab moved the second voice's rests above everything instead, so a rest of
  the stems-down voice ended up above the staff.
- **Note heads in alphaTex** — alphaTex had no way to write a note's own head symbol (`Note.style.noteHead`),
  so the x heads of a spoken vocal line became normal heads when a MusicXML score was written out as
  alphaTex. The note properties `head <MusicFontSymbol name>` (e.g. `C4{head noteheadXBlack}.4`) and
  `headcenter` (`noteHeadCenterOnStem`) now read and write it.
- **Empty beats in alphaTex** — the MusicXML importer fills a `<forward>` gap with an empty beat
  that draws nothing and lasts the whole gap (`Beat.isEmpty`, `overrideDisplayDuration`). alphaTex
  wrote it as a plain rest of its nominal length (a 256th), so everything after it in the voice
  moved earlier. The beat property `empty [ticks]` (e.g. `r.256{empty 1920}`) now reads and writes it.
- **Hidden first staff** — `StaffSystem.getBarX` read the first staff of the first track straight
  from the model, so hiding that staff (every notation flag off) crashed the horizontal layout with a
  null renderer. It now reads the first staff that is actually drawn.
- **Horizontal bounds lookup built once** — `HorizontalScreenLayout` built the bounds lookup of the
  whole staff system once per partial, so with one bar per partial the lookup held every bar once for
  each bar in the score. A 132-bar song kept 17,424 bar bounds instead of 132. It is now built once,
  before the partials are registered.
