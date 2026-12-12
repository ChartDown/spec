# Changelog

## 1.0 (release candidate)
- No change to the syntax. A 0.11 chart reads the same, with the same JSON form and canonical text; only the version line says `chartdown: 1.0`.
- The compatibility rules (spec 3) apply from here on: a chart that reads with no warnings in 1.0 reads the same in every 1.x.
- How the candidate becomes 1.0 (spec 3): it changes only to fix a mistake, and the label comes off when ChartDown/parser passes every conformance case and the ChartDown App reads and writes 1.0 charts with it, after at least 30 days with no change to how a chart reads.
- A 1.x parser may read a 0.x file by its own rules, with no warning for the version (spec 3).
- Playground: `%%` sits on the barline between its two bars, a bar's marks wrap to a second line instead of covering the chords, and marks on a held chord clear the diamond. The syntax tour's expression row is split in two.
- Version 1.0 in the spec, examples, guides, landing, playground and conformance cases.

## 0.11 (draft)
- Vamps: `:| vamp` repeats until the MD cues the way out. The first ending is the loop, the last the way out; the play order gives a vamp as many passes as its endings, cues and MD notes for one pass name, at least 2 (spec 10).
- Accents: `4>`, hit it hard and let it ring. `1^`, the housetop Nashville charts draw for a choke, is a stab like `1!` (spec 8).
- Optional chords: `(5)`, a passing chord the players may play or leave out (spec 8).
- Two-bar repeats: `%%` repeats the two bars before it and counts as two bars (spec 7).
- Feel marks: `{half time}`, `{double time}`, `{normal time}`, until the next feel mark; the tempo doesn't change (spec 9).
- Dynamics for some players or one pass: `{drums: p}`, `{2x: f}`, `{2x bass: ff}`. Only dynamics take instruments and passes (spec 9).
- `{cresc}` and `{decresc}` last until the next dynamic, and a renderer may draw them as a hairpin (spec 9).
- Bar numbers are defined: from 1 in each section, across its rows, repeats not expanded; a pickup is bar 0; `%%` counts two; a `@use` copy numbers from 1; section names match without case or outer spaces (spec 5.4).
- Letter views for Bb, Eb and F instruments, picked by the player (spec 12).
- `:beats` says where a chord falls, not a full rhythm; a swing or triplet feel goes in `feel` (spec 5.1).
- Roadmap: layers (a companion spec, anchored by 5.4) and `capo` may come in 1.x; hairpins with their own syntax, rehearsal marks and key changes inside a row are not planned (spec 16).
- **Changes in how a 0.10 chart reads:**
  - A quality with a sign outside the list in spec 6 (`1^7`, `1:2/3`, `5*`) can't be read, with a warning. In 0.10 it passed through as the quality.
  - `1^` is a stab and `1>` an accent, where they were qualities. `(5)` is an optional chord, where it was a warning.
  - `{half time}`, `{double time}` and `{normal time}` are feel marks, not cues.
  - `{drums: p}`, `{2x: f}` and other dynamics with instruments or passes are dynamics, not cues.
  - Braces with only signs (`{<}`, `{*}`) are a warning and add nothing, where they were cues. They are kept for later versions.
  - `%%` and `:| vamp` were warnings and now read.
- JSON form: `accent` and `optional` on chords, the `repeat2` item with its `part`, and `vamp`, `timeFeel` and `roleDynamics` on bars (Appendix A). Canonical text: where each one is written (Appendix C).
- Conformance: 20 new cases, among them a new file for 5.4 (199 in all).
- Guides, syntax tour and playground: the new marks. The playground draws an accent as `>`, an optional chord in parentheses, `%%`, a vamp as "vamp, until cue", feel marks and dynamics for some players.
- Version 0.11 in the spec, examples, guides, landing and playground.

## 0.10 clarifications
- What MUST, SHOULD and MAY mean in the spec: BCP 14 (RFC 2119 and RFC 8174), only in capitals.
- Line endings (spec 2): a parser ignores every carriage return and a byte order mark at the start, so a file saved with CRLF on Windows reads the same, with the same line numbers. Writers save LF with no byte order mark (spec C).
- Compatibility (spec 3): what 1.0 will promise. A 1.x version only adds; a chart that reads with no warnings reads the same, with the same JSON form and canonical text, in every later 1.x. Breaking changes wait for 2.0, and a deprecated spelling keeps reading until then.
- Grammar (spec 15): `NL`, `text`, `value` and `UTF8-non-ascii` are defined; `CHAR` is no longer used.
- Conformance: 2 cases for line endings and the byte order mark (179 in all). A `chartdown` block can say `crlf` or `bom` after its name, and the runner gives the parser the chart that way.
- README: ChartDown/parser reads 0.10.
- Charts read the same as before.

## 0.10 (draft)
- How an app writes ChartDown from the JSON form: the canonical text (spec Appendix C). A chart built with a toolbar or a grid saves the same way in every app and reads back as the same chart; writing it again changes nothing. Header order, notes, `@use`, when `@key`, `@meter` and `@tempo` are written, the order of the parts of a bar, one spelling for reserved words, and which `:beats` are written. An editor that changes a hand-written file keeps the lines it doesn't touch, with their comments and spellings (C.6).
- The syntax doesn't change. Every 0.9 chart parses the same, except a `@key` just before `@use` (below).
- Clarified: navigation marks keep their order in `nav` (spec C.4), so `5 {D.S. al coda} {to coda}` writes back as it is.
- A `@key` just before `@use` in the same section now applies to the copy (spec 5.2): `## Last chorus`, `@key D`, `@use Chorus` plays the chorus in D. In 0.9 the copy kept the key in effect when the section started, so that `@key` only changed the sections after it. Charts without a `@key` between a section name and its `@use` read the same. Guides: one line on it.
- Guides: `sus` alone is a sus4, and `sus2` is written as it is.
- Conformance: 20 writer cases in `C-writing-chartdown.md`, and a 5.2 case for `@key` before `@use` (177 in all). With a `write` function in the adapter, the runner also reads back every parser case with no warnings through the writer.
- Playground: `toChartDown(json)`, the reference writer, and `chartdown: 0.10`.
- Version 0.10 in the spec, examples, guides, landing and playground.

## 0.9 (draft)
- A tempo can say what one beat is: `tempo: 58 q.`, `@tempo 87 q`, with `h`, `h.`, `q`, `q.`, `e`, `e.`, `s`, and `?` when it isn't known yet. Without a unit, 6/8, 9/8 and 12/8 count the dotted quarter note and every other meter its bottom number. Tempos can have decimals. A tool converts tempos to eighth notes per minute to compare or play them (spec 11.3).
- JSON form: `rows[].tempoUnit` and `rows[].tempoEpm` (Appendix A).
- Conformance: 8 new cases for beat units (156 in all).
- Guides, syntax tour and playground: tempo units; the playground shows a tempo with its unit as written.
- Version 0.9 in the spec, examples, guides, landing and playground.
- New example: Amazing Grace (public domain hymn, 3/4, six verses with `@use`). The playground's example list shows it and the syntax tour, and opens with it; the made-up songs stay in `examples/` but leave the list.

## 0.8 (draft)
- A count on `@use` plays the copied section several times: `@use Bridge 2 3x` (or `x3`). Each time through plays it as written, so its own repeats, endings and cues for one pass start over; after a D.S. or D.C. jump it plays once (spec 5.2). MD notes for one pass in that section need no repeat of their own (spec 9.1).
- JSON form: `sections[].times` (Appendix A).
- Conformance: 6 new cases for `@use` counts (148 in all).
- Guides and the syntax tour: `@use ... 2x`. Playground: reads the count, shows it as `×N` on the section and in the song form, and accepts `chartdown: 0.8`.
- Version 0.8 in the spec, examples, guides, landing and playground.

## 0.7 (draft)
- Chord quality vocabulary: canonical forms (`m7`, `maj7`, `m7b5`, `dim7`, `7#9`, `9sus`, ...) and aliases (`-7`, `M7`, `Δ`, `ø`, `°7`, `+`, `sus4`, parentheses). A quality outside the vocabulary passes through as written (spec 6).
- `numbering: 6m` header: in a minor key, numbers count from the relative major, so the tonic is `6m`. `1m` stays the default (spec 3).
- Formal grammar in ABNF (spec 15). Directive names in any case; a `@key` it cannot read is a warning.
- JSON form: `numbering`, `rows[].minor`, and `quality` in its canonical form (Appendix A).
- Conformance: 19 new cases (142 in all), and the existing cases updated for the new JSON fields.
- Guides: `numbering: 6m` and common quality spellings. Syntax tour: quality aliases.
- Playground: quality aliases, `numbering: 6m`, any-case directives.
- Playground: print or save a PDF of the chart as the current view and key show it; new chart, open and download a `.chartdown` file; the draft stays in the browser; interface in English and Spanish.
- Guides and the new-chart template: chord letters (`G | C D | Em`) are a fine way to start; the chart still shows in numbers.
- Playground: New, Open and Download sit in the editor's menu bar, Copy text and Copy JSON at its foot, and the examples below it.

## 0.6 clarifications
- Conformance suite: 123 cases in `conformance/`, one file per spec section, checked by `node conformance/run.mjs` (spec Appendix B). Cases come from the ChartDown App parser and were checked against the playground.
- Spec rules that were left open: a header with no closing line, unknown versions (3), unknown names in cues and role names in the JSON form (4.1), `@use` with its own rows (5.2), meter and tempo across sections (11.2, 11.3), minor qualities in number display, minor-key spelling and transposed key names (12), warning lines and order (13).
- Playground: warnings for an unknown version, a header with no closing line, an unknown name in a cue and `@use` with its own rows; warnings carry their line; JSON roles use their spec names; minor keys spell like their relative major; transposed key changes take their common name; `6m7` shows as `6-7` in numbers.

## 0.6 (draft)
- Meter and tempo changes: `@meter N/D`, `@tempo N`, and `[m:N/D]` for one bar (spec 11.2, 11.3).
- Tempo marks `{rit}`, `{accel}`, `{a tempo}` as reserved words (spec 9).
- Cues and MD notes for one pass of a repeat: `{2x drums: in}`, `> MD 2x bass: ...` (spec 9.1).
- Repeat counts written `:| 3x`. The older form `:| x3` still works.
- Navigation marks on bars: `{segno}`, `{coda}`, `{to coda}`, `{fine}`, D.S. and D.C. jumps (spec 10.1). Charts from 0.4 and 0.5 parse the same; a mark that was free text now has its meaning, and an incomplete jump is only a warning.
- JSON form of a parsed chart (spec Appendix A).
- New example: Northbound (D.S. al Coda, 6/8 bridge, 2/4 bar, cues for one pass).
- Playground: play order, meter and tempo marks, pass tags, Copy JSON.
- Syntax tour rewritten to show every feature of the spec, one section each, named after its spec section.

## 0.5 (draft)
- Pickup bars: `[p:N]` at the start of a section's first bar (spec 5.3).
- Partial rests and stops: `x:beats`. Tokens without `:beats` share what is left of the bar (spec 5.1).
- Sixteenth-note push `''`, next to the eighth-note push `'` (spec 8).
- Unison riffs: `R[ ... ]` (spec 7.1).
- Playground: pickup bars drawn narrower and numbered as bar 0, riff and short-push rendering.
- Roadmap: navigation (segno, coda, D.S., D.C.) redesigned and deferred; tempo and meter changes, rehearsal marks.

## 0.4 (draft)
- New standard instrument roles: saxophone (`sax`), trumpet (`tpt`), trombone (`tbn`), violin (`vln`).
- New `instruments` header field to declare custom instrument roles.
- Playground: View menu and labels for the new instruments.

## 0.3 (draft)
- New `chartdown` header field declares the spec version of a file.
- Removed the `ccli` header field.
- Lyric landmarks limited to 8 words; parsers warn above the limit.
- Roadmap: layers, custom instruments, JSON form.
- Examples replaced with original songs written for this repository.

## 0.2 (draft)
- MD notes for specific instruments, per-instrument bar cues and views.
- Minor keys, `feel` header, `@key` key changes, beat-count checks.

## 0.1 (draft)
- First draft.
