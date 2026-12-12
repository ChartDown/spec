# ChartDown Specification

**Version 1.0 (release candidate)** · File extension: `.chartdown` · Encoding: UTF-8

This specification is released under CC0 1.0 Universal. Anyone may implement,
extend, or redistribute it, with no permission needed.

ChartDown is an independent design. The only thing it shares with other chart
formats is the Nashville Number System, a public musical convention.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be read as
described in BCP 14 (RFC 2119 and RFC 8174) when, and only when, they appear in
capitals, as here. Everything else in this spec, including its examples, is a
plain description of the format.

## 1. Goals

1. Easy to type, and easy to read as raw text.
2. Describe what a band needs: the form, the bars, the chords, and how the
   music director (MD) wants every part played.
3. **Make MD directions readable in every section, for every player.** A
   drummer can read only the drum notes. The MD can read only the cues.
4. Work for any song: major or minor, any meter, key changes.
5. Work with numbers or letters, and convert between them.
6. Stay small. Unknown things are warnings, never crashes.

## 2. File structure

A file has an optional header, then one or more sections.

```
---
title: Song Title
key: G
---

## Section name
> MD: A note for the band.
> MD drums: A note only for the drummer.
1 | 4 | 5 | 1
```

Sections appear in **play order**. If a section plays twice, write it twice
(use `@use` to avoid retyping, see 5.2), or jump back to it with the navigation
marks in 10.1.

Blank lines are ignored. A line beginning with `//` is a comment and is not
rendered.

**Text and line endings.** A file is UTF-8 text. A line ends with a line feed
(LF). A parser MUST ignore every carriage return (CR), so a file saved with
CRLF line endings reads the same as one saved with LF, with the same line
numbers. A byte order mark (U+FEFF) at the very start of the file MUST be
ignored. Writers save LF only, with no byte order mark (Appendix C).

## 3. Header

The header sits between two lines of three dashes, at the very top of the file.
Each line is `name: value`. Names are case-insensitive.

| Name | Meaning | Example |
|---|---|---|
| `chartdown` | Version of this spec the file was written for | `1.0` |
| `instruments` | Extra instrument roles used in this file (see 4.1) | `cello, banjo` |
| `title` | Song title | `Open Road` |
| `artists` | Writers or artists | `A, B` |
| `key` | Home key. Add `m` for a minor key | `G`, `Bb`, `F#`, `Em` |
| `tempo` | The tempo at the start, with an optional beat unit (see 11.3) | `72`, `58 q.`, `74.5` |
| `meter` | Time signature at the start (see 11.2 for changes) | `4/4`, `3/4`, `6/8`, `12/8` |
| `feel` | Groove or style, free text | `Slow shuffle` |
| `numbering` | How numbers count in a minor key: `1m` (default) or `6m` | `6m` |

Unknown names are kept and may be shown by a renderer. If `key` is missing,
`C` is assumed. If `meter` is missing, `4/4` is assumed.

If the closing `---` line is missing, the header ends at the first section line
(`##`), with a warning on line 1.

**Versions.** A parser SHOULD warn, on the `chartdown` line, when the file
declares a version it does not read, and then read the file anyway. A file with
no `chartdown` line is read as the latest version the parser knows.

**Compatibility.** A version is `MAJOR.MINOR`, such as `0.10` or `1.2`. Before
1.0, a version may change how a chart reads, and the changelog (17) says how.
From 1.0 on:

- A 1.x version only adds to the format. A chart that reads with no warnings
  in one 1.x version reads the same in every later 1.x version: the same
  JSON form (Appendix A) and still no warnings. A later version MAY add fields
  to the JSON form, but never removes a field or changes what it means.
- A chart that reads with warnings may read differently in a later 1.x
  version, because new syntax can give a meaning to text that had none (an
  unknown directive, a token that could not be read).
- The canonical text (Appendix C) of a chart with no warnings stays the same
  in every later 1.x version.
- Anything else, such as a new meaning for something that already reads, is
  a breaking change, and waits for 2.0.
- A spelling that the spec wants to retire is marked as deprecated, and
  parsers keep reading it with no warning until the next major version. Only
  a spelling that Appendix C does not write can be deprecated in 1.x.

A parser for a 1.x version reads every 1.x version up to its own. A file that
declares a later 1.x version may use things it does not know yet, which give
warnings (13), and everything else in the file still reads. A 1.x parser MAY
read a file that declares a 0.x version by its own rules, with no warning for
the version; the changelog (17) says what read differently before 1.0.

**Release candidate.** This text is the release candidate for 1.0. Files
written for it declare `chartdown: 1.0`, the same as they will once it is
final. While it is a candidate, it changes only to fix a mistake, and the
changelog says how. It stops being a candidate, with no change to the syntax,
when ChartDown/parser passes every case in `conformance/` and the ChartDown
App reads and writes 1.0 charts with it, after at least 30 days with no change
to how a chart reads. A fix that changes how a chart with no warnings reads
starts the 30 days again.

**Minor keys.** In a minor key, `1` is the tonic. The tonic chord is `1m` and
the relative major is `b3`. Example: in `key: Em`, `1m` is Em and `b3` is G.

**`numbering: 6m`.** Some players number a minor-key song from its relative
major, so the tonic chord is `6m`. A file that says `numbering: 6m` counts
numbers that way in every minor key, including keys set with `@key`: in Em,
`6m` is Em, `1` is G, `4` is C and `3` is B. Major keys are not affected.
Letters mean the same in both, and so does the JSON form (Appendix A), which
gives each chord's distance from the tonic. Any other value is a warning, and
`1m` is used.

## 4. Sections and notes

- `## Name` starts a section. The name is free text.
- `> text` adds a note to the current section.
- `> MD: text` is a **music director note** for the whole band.
- `> MD <instruments>: text` is an MD note for specific players.
- `> MD 2x: text` or `> MD 2x <instruments>: text` is an MD note for one pass
  of the section's repeat (see 9.1).

```
## Chorus
> MD: Open it up a little. Don't go all out yet.
> MD drums: Light groove. Hi-hat or ride, no crashes.
> MD bass, keys: Root notes only.
> MD 2x drums: Add the crash on the second pass.
```

### 4.1 Instruments (roles)

`<instruments>` is one or more names separated by commas, `/`, `&` or spaces.

| Role | Accepted names |
|---|---|
| everyone | `all`, `band`, `everyone` (also the default when no name is given) |
| drums | `drums`, `drum`, `perc` |
| bass | `bass` |
| keys | `keys`, `piano`, `pad`, `synth` |
| guitar | `gtr`, `guitar`, `eg`, `ag` |
| vocals | `vox`, `vocals`, `lead`, `bgv`, `bgvs` |
| saxophone | `sax`, `saxophone` |
| trumpet | `tpt`, `trumpet` |
| trombone | `tbn`, `trombone` |
| violin | `vln`, `violin` |

**Custom instruments.** Any other instrument can be used if the header declares
it in `instruments:`, a comma-separated list of lowercase ids (letters, digits
and `-`). A declared id works everywhere a role does: `> MD cello: ...` and
`{cello: in}`. Renderers show it with its id capitalized unless they know a
better label.

An undeclared, unknown name is a warning, and the note is shown to everyone so
nothing is lost. The same goes for a cue (see 9): `{kazoo: in}` is a warning,
and the whole text `kazoo: in` becomes a cue for everyone.

In the JSON form (Appendix A), a role is written with its name in the Role
column (`everyone`, `guitar`, `vocals`, ...), and a custom role with its id.

### 4.2 Views (what players read)

A renderer SHOULD offer these views, because they are the point of the format:

- **Everyone:** all notes, with a visible tag for notes meant for specific
  players.
- **Per instrument:** only notes for that instrument, plus notes for everyone.
- **MD cues only:** for each section, the MD notes, plus every bar-level
  dynamic and cue (see 9), listed by bar number, with no chord grid.

Notes marked `MD` SHOULD be visually distinct from plain `>` notes.

## 5. Bars

Any other line inside a section is a **row** of bars. A row is one printed line
of the chart. Bars in a row are separated by `|`. The leading and trailing `|`
are optional.

```
1 | 4 | 5 | 1
```

### 5.1 Chords in a bar

Chords inside one bar are separated by spaces and **share the bar evenly**.

```
1 4 | 6m 5
```

To split unevenly, add `:beats` to a chord. Beats may be fractional.
Beats are counted in the units of the top number of the meter in effect for
that bar (4 in 4/4, 3 in 3/4, 6 in 6/8, 12 in 12/8; see 11.2). If any chord in
a bar has `:beats`, the beats SHOULD add up to the meter's top number. A
renderer SHOULD warn when they do not.

Tokens in the same bar that have no `:beats` share the beats that are left over
evenly. This also applies to rests (`x`) and riffs (see 7 and 7.1).

`:beats` says where a chord falls, not a full rhythm. Like a written Nashville
chart, ChartDown leaves exact rhythm to the players, with pushes, holds and
stabs (8) for the hits that matter. A swing or triplet feel goes in the `feel`
header (3).

```
1:3 4:1        four beats in 4/4: three of 1, one of 4
1! x:3         one beat of 1 (stab), then three beats of rest
```

### 5.2 Reusing a section

`@use Name` as the only content line of a section copies the rows of the
earlier section called `Name`. The new section keeps its own notes. If the key
changed since the original, the copied rows use the key in effect at the `@use`
line, so a `@key` just before it in the same section applies to the copy. They
keep the meter and tempo they had in the original.

A section with `@use` and rows of its own keeps its rows, with a warning on the
`@use` line. A `@use` of a name with no earlier section is a warning on that
line.

```
## Chorus 2
> MD: A touch bigger.
@use Chorus

## Last chorus
> MD: Up a whole step.
@key D
@use Chorus
```

A count after the name plays the copied rows that many times in a row:
`@use Bridge 2 3x` (or `x3`, as in 10). Each time, the rows play exactly as
written in the original: their own repeats, endings and cues for one pass
(see 9.1) start over. So a section that already repeats plays its repeated
bars count times its own repeat, and its other bars count times.

```
## Bridge 2
|: 6m | 4 :| 2x
1 | 5

## Bridge 3
> MD: Build every time.
@use Bridge 2 2x
```

Bridge 3 plays `6m | 4`, `6m | 4`, `1 | 5`, then all of it again: `6m | 4`
four times and `1 | 5` twice. The last word of the line is a count when it is
a number with `x` (`2x`, `x2`); the rest is the section name. `0x` is read as
`1x`, with a warning. After a D.S. or D.C. jump, the section plays once, the
same way repeats play their last pass only (see 10.1).

### 5.3 Pickup bars

A bar that starts with `[p:N]` is a **pickup** (anacrusis): an incomplete bar
of `N` beats that leads into the first full bar. `N` counts in the same units
as `:beats` (see 5.1) and MUST be greater than 0 and less than the meter's top
number.

- A pickup MUST be the first bar of a section. Anywhere else it is a warning.
- The chords in a pickup share its `N` beats. If any has `:beats`, they SHOULD
  add up to `N` (not to the meter's top number).
- A pickup is **bar 0**. The first full bar is bar 1, and the pickup is not
  counted in a section's bar count.
- A renderer SHOULD draw a pickup narrower than a full bar, in proportion to
  `N`.

```
## Intro
> MD gtr: Pickup on beat 3.
[p:2] 5 | 1 | 4 | 5 | 1
```

### 5.4 Bar numbers

Every bar has a number in its section, so a note, a cue sheet or a tool can
point to it.

- Bars are numbered from 1 in each section, in the order they are written,
  across all its rows. Repeats and endings are not expanded: a repeated bar
  keeps one number.
- A pickup (5.3) is bar 0.
- `%%` (7) counts as two bars, the two bars it stands for.
- An empty bar between two `|` is not a bar (15), so it takes no number.
- A section made with `@use` (5.2) numbers its copied bars from 1, as the
  original does, whatever its count.
- Section names are compared without case and without spaces at both ends:
  `@use chorus` finds `## Chorus`. When two sections have the same name, the
  first is the first occurrence, the next the second, and so on.

The play order in the JSON form (Appendix A) points to bars by these numbers.

## 6. Chords

A chord is `root` + optional `quality` + optional `/bass`.

**Root**
- Number: `1` to `7`, optionally with `b` or `#` in front (`b7`, `#4`).
- Letter: `A` to `G`, optionally with `b` or `#` after (`Bb`, `F#`).

A file may mix numbers and letters. Numbers are relative to the current key.

**Quality** (written directly after the root, up to `/` or the end of the chord)

A quality is a base, an extension, alterations, `sus` and additions, in that
order, each optional:

| Part | Canonical text |
|---|---|
| Base | `m` (minor), `dim`, `aug` |
| Extension | `6`, `7`, `9`, `11`, `13`, `69`, `maj7`, `maj9`, `maj11`, `maj13` |
| Alterations | `b5`, `#5`, `b9`, `#9`, `b11`, `#11`, `b13`, `#13`, and `alt` |
| Suspension | `sus` (a fourth), `sus2` |
| Additions | `add2`, `add4`, `add9`, `add11`, `add13` |

`5` alone is a power chord. Examples: `m7`, `maj7`, `m7b5`, `dim7`, `7#9`,
`9sus`, `madd9`, `mmaj7`, `13#11`.

**Aliases.** Before a quality is read, these spellings take their canonical
form:

| Written | Canonical |
|---|---|
| `-`, `min`, `mi` at the start | `m` (`-7` is `m7`) |
| `ø`, `ø7` | `m7b5` |
| `°`, `o` / `°7`, `o7` | `dim` / `dim7` |
| `+` at the start | `aug` |
| `Δ` alone | `maj7` |
| `Δ`, `M` or `ma` before a number | `maj` (`M7` is `maj7`, `Δ9` is `maj9`) |
| `sus4` | `sus` |
| `(` and `)` | dropped (`7(b9)` is `7b9`) |

A parser SHOULD give a quality in its canonical form, in the JSON form too. A
quality that does not fit this vocabulary passes through as written, with no
warning, and a renderer shows it as written.

**Signs in a quality.** A quality is made of letters, digits, `#`, `+`, `-`,
`(`, `)`, `,` and the alias signs `°`, `ø` and `Δ`. A chord whose quality has
any other sign, such as `1^7` or `1:2/3`, cannot be read: it is a warning, and
the rest of the bar is still read (13). The other signs are kept for marks
(8), so a mark is never read as part of a quality.

**Reading roots.** A number root is one digit, so in `57` the root is `5` and
the quality is `7`. After a letter, `b` or `#` belongs to the root, so `Bb9` is
Bb with a `9`, not B with a `b9`.

**Slash chords:** `1/3`, `G/B`. The bass note uses the same number or letter
rules as the root.

**Examples:** `1`, `6m`, `5sus`, `4add9`, `b7`, `1/3`, `Em`, `Bb/D`.

## 7. Special bars and rests

| Token | Meaning |
|---|---|
| `x` | No chord (N.C.) for a full bar |
| `x:beats` | No chord for part of a bar (a partial rest or stop), for example `1! x:3` |
| `R[ ... ]` | Unison riff: a line played in single notes (see 7.1) |
| `%` | Repeat the previous bar |
| `%%` | Repeat the previous two bars. It stands alone in a full bar and counts as two bars (5.4), so `1 \| 4 \| %%` is four bars: 1, 4, 1, 4 |
| `=` | Continue the previous chord, tied across the barline |

`%%` with other tokens in its bar, or in a pickup or a one-bar meter, is a
warning, and the sign is skipped. `%%` with fewer than two bars before it in
its section is a warning; it still counts as two bars.

### 7.1 Unison riffs

`R[ notes ]` marks a line that the band plays in unison, as single notes
instead of chords. It is a token like a chord: it shares its bar with the other
tokens, or takes `:beats` after the closing bracket.

Each note is a root as in 6 (a scale degree such as `3` or `#4`, or a letter
such as `Bb`), with no quality and no bass. A note may take `:beats`, and `x`
inside the brackets is a rest. Notes without `:beats` share the riff's beats
evenly.

```
> MD gtr, tpt: Unison riff in bar 2.
1 | R[ 1 3 4 #4 5 ] | 1 | R[ 5:1 b7:1 x:2 ]
```

A riff says what is played, not who plays it. Name the players in an MD note or
a cue (see 4 and 9). Octave and exact rhythm are outside the scope of the
format.

## 8. Expression marks

Marks attach to a chord. Order inside a token:

`'` or `''` (push) · `(` `)` (optional) · `<` `>` (hold) · chord · `:beats` ·
`>`, `!` (or `^`) and `~`

| Mark | Where | Meaning | Example |
|---|---|---|---|
| `'` | before | **Push**: play early, an eighth note ahead | `'4` |
| `''` | before | **Short push**: play early, a sixteenth note ahead | `''4` |
| `<` `>` | around | **Hold**: a long sustained chord (diamond) | `<1>` |
| `(` `)` | around | **Optional chord**: a passing chord the players may play or leave out, keeping the chord before it | `(5)` |
| `>` | after | **Accent**: hit it hard, and let it ring | `4>` |
| `!` or `^` | after | **Stab** (choke): short, accented, cut off. `^` is the housetop many Nashville charts draw for it | `1!`, `1^` |
| `~` | after | **Fermata**: hold until cued | `<1>~` |

Pushes are note values (eighth, sixteenth), whatever the meter. Several marks
can combine: `'4:2!`, `(<5>)`, `'1>~`. The marks after the chord may come in
any order, and `1^!` is one stab. A `>` right after `<chord` closes the hold,
so `<1>` is a hold and `<1>>` an accented hold.

The parentheses go around the chord and its hold, inside the push and before
`:beats`: `'(5):2`. An optional chord takes its share of the bar like any
other chord. In `7(b9)`, parentheses after a root are part of the quality (6).

## 9. Dynamics and cues

Text in curly braces `{ }` attaches to the bar it appears in.

- **Dynamics:** `{pp}`, `{p}`, `{mp}`, `{mf}`, `{f}`, `{ff}`, `{cresc}`,
  `{decresc}`. Renderers draw these as dynamic marks. `{cresc}` and
  `{decresc}` last until the next dynamic, and a renderer MAY draw them as a
  wedge (a hairpin) up to it.
- **Dynamics for some players:** `{drums: p}` is a dynamic for the drummer
  only, and `{2x: f}` or `{2x bass: f}` a dynamic for one pass (9.1). Only
  dynamics take instruments and passes: `{drums: rit}` is an ordinary cue.
- **Cues for everyone:** any other text, for example `{watch me}`.
- **Cues for one instrument:** `{instrument: text}`, using the roles in 4.1.

```
{p} 1 {drums: in} | 4 | 5 {bass: walk up} | 1
```

- **Tempo marks:** `{rit}`, `{accel}`, `{a tempo}`. Renderers draw these as
  tempo marks. A lasting tempo change uses `@tempo` (see 11.3).
- **Navigation marks:** `{segno}`, `{coda}`, `{to coda}` and the jumps listed
  in 10.1.
- **Feel marks:** `{half time}`, `{double time}` and `{normal time}`. The
  band plays the groove at half or double the pulse, or back to normal, from
  this bar until the next feel mark, across sections. The tempo stays the
  same: a feel mark does not change what `@tempo` counts (11.3).

Dynamics, tempo marks, navigation marks and feel marks are **reserved words**:
they are case-insensitive, and dots and spaces inside them are ignored
(`{D.S. al Coda}` and `{ds al coda}` are the same mark). Hyphens are ignored in
feel marks too: `{half-time}` is `{half time}`. Any other text is a cue.

**Braces with only signs**, such as `{<}`, `{>}` or `{*}` (no letter, digit
or character beyond ASCII), are kept for later versions of ChartDown. They are
a warning, and nothing is added to the bar.

### 9.1 Cues for one pass

Inside a repeat, a cue or an MD note can apply to one pass only. Write the pass
as a number followed by `x`, the same way a repeat counts passes (`:| 3x`, see
10), before the instruments. Several passes are separated by commas.

```
|: 1 {2x drums: in} | 4 | 5 {1x,3x: stop} | 1 :| 3x
```

- `{2x: text}` is for everyone on the second pass. `{2x drums: text}` is for
  the drummer on the second pass.
- `> MD 2x: text` and `> MD 2x bass: text` apply to a pass of the repeat in
  that section. In a section that plays a copy more than once (`@use Name 3x`,
  see 5.2), they apply to that time through the copy.
- The pass only counts as a pass when a `:` follows it, with or without
  instruments in between. `{2x louder}` is ordinary cue text.
- A pass on a bar outside any repeat, or on a note in a section with no repeat
  and no `@use` count, is a warning.

A quoted string `"like this"` attaches a **lyric landmark** to the bar. Keep it
short: a few words that tell the band where they are. A landmark SHOULD be at
most **8 words**, and a parser SHOULD warn when it is longer (see 14).

```
{mf} 6m 5 4 1 "You are good" | 6m 5 4 1
```

## 10. Repeats, endings and navigation

| Syntax | Meaning |
|---|---|
| `\|:` at the start of a row | Repeat starts at the first bar |
| `:\|` at the end of a row | Repeat ends at the last bar |
| `:\| 3x` | Play the repeated bars three times in total (default is 2). `:\| x3` is the same (0.5 and earlier) |
| `:\| vamp` | **Vamp**: repeat until the MD cues the way out |
| `[1]` at the start of a bar | First ending |
| `[2]` at the start of a bar | Second ending |
| `[1,2]` | An ending used on several passes |

```
|: 1 | 4 | 1 | [1] 5 :| 2x
[2] 5 4 5 1 |
```

A `:|` with no `|:` before it in the same section repeats from the first bar of
the section. An ending covers its bar and the bars after it, up to the end of
its row or the next ending.

**Vamps.** `:| vamp` (in any case) repeats the bars an open number of times,
until the MD cues the band out. The band then plays on past the `:|`.

```
## Outro
> MD: Vamp until I cue the ending.
|: 4 | 5 | 6m | [1] 1 :| vamp
[2] <1>~
```

- In a vamp, the first ending is the loop: it plays on every pass but the
  last. The last ending is the way out.
- Cues and MD notes for one pass (9.1) work in a vamp: `{3x drums: in}`
  comes in on the third time through.
- The JSON form and the play order (Appendix A) can't know how long the band
  vamps. They play a vamp as many passes as its endings, cues and MD notes
  for one pass name, at least 2, and the last of them is the way out.
- After a D.S. or D.C. jump, a vamp plays its last pass only, like other
  repeats (10.1).
- A renderer SHOULD mark a vamp as open, for example "vamp" or "until cue",
  in place of a count.

### 10.1 Navigation

Navigation marks are written as reserved words in curly braces (see 9) and
attach to a bar, so a jump can land in the middle of a section.

| Mark | Where it acts | Meaning |
|---|---|---|
| `{segno}` | start of the bar | The place a D.S. jumps back to |
| `{coda}` | start of the bar | The place a "to coda" jumps forward to |
| `{to coda}` | end of the bar | Jump to `{coda}`, only after a D.S. or D.C. |
| `{fine}` | end of the bar | The end, only after a D.S. or D.C. |
| `{D.S.}` | end of the bar | Jump back to `{segno}` and play to the end |
| `{D.S. al coda}` | end of the bar | Jump back to `{segno}`, then take the coda |
| `{D.S. al fine}` | end of the bar | Jump back to `{segno}`, then stop at `{fine}` |
| `{D.C.}`, `{D.C. al coda}`, `{D.C. al fine}` | end of the bar | Same, from the first bar of the song |

```
## Verse
{segno} 1 | 4 | 6m | 5

## Chorus
4 | 1 | 5 {to coda} | 6m
4 | 1 | 5 | 5 {D.S. al coda}

## Outro
{coda} 4 | 5 | <1>~
```

Play order: Verse, Chorus, then back to the Verse, the Chorus up to
`{to coda}`, and the Outro.

- `{to coda}` and `{fine}` are ignored until the jump has been taken.
- A song has at most one jump. After it, each repeat is played once, taking
  its last ending.
- A jump with no target (a D.S. with no `{segno}`, "al coda" with no `{to coda}`
  or `{coda}`, "al fine" with no `{fine}`), a second jump, or a mark used twice
  is a warning. The chart still renders as written.
- A renderer SHOULD be able to show the expanded play order.

## 11. Key, meter and tempo changes

### 11.1 Key

`@key X` on its own line changes the key from the next row onward, and stays
in effect until the next `@key`. Numbers after it are relative to the new key.
Renderers SHOULD mark the change.

```
## Last chorus
> MD: Up a whole step. Count it in on the last bar.
@key E
1 | 4 | 5 | 1
```

Add `m` for a minor key: `@key Am`.

### 11.2 Meter

`@meter N/D` on its own line changes the meter from the next row onward, like
`@key`, and stays in effect across sections until the next `@meter`. For a single bar in another meter, start that bar with `[m:N/D]`. The
bar after it goes back to the meter in effect.

```
## Bridge
@meter 6/8
1 | 4 | 5 | 1
@meter 4/4
4 | 5 | [m:2/4] 5 | 1
```

A pickup (see 5.3) counts in the meter in effect, and a bar MUST NOT have both
`[p:N]` and `[m:N/D]`. Renderers SHOULD mark meter changes.

### 11.3 Tempo

`@tempo N` on its own line changes the tempo from the next row onward, and
stays in effect across sections until the next `@tempo`. For gradual changes
use the tempo marks `{rit}`, `{accel}` and `{a tempo}` (see 9). Renderers
SHOULD mark tempo changes.

**The beat unit.** A tempo, in the `tempo:` header or after `@tempo`, is a
number of beats per minute, optionally followed by the note value that one
beat is, so the tempo can't be read two ways:

| Unit | One beat is |
|---|---|
| `h` | a half note |
| `h.` | a dotted half note |
| `q` | a quarter note |
| `q.` | a dotted quarter note |
| `e` | an eighth note |
| `e.` | a dotted eighth note |
| `s` | a sixteenth note |

```
---
meter: 6/8
tempo: 58 q.
---
```

`58 q.`, `87 q` and `174 e` are the same speed. The number MAY have decimals
(`74.5`), and a space between the number and the unit is optional.

**Without a unit**, a tempo counts the beat of the meter in effect for each
row: its bottom number (a half note in 2/2, a quarter note in 4/4 and 6/4, an
eighth note in 7/8, a sixteenth note in 6/16), except in 6/8, 9/8 and 12/8
(any meter over 8 whose top number is a multiple of 3 greater than 3), where
it counts the dotted quarter note, the pulse a band feels and the way charts
and click tracks give these tempos. So `tempo: 58` in 6/8 is `58 q.`, and a
later `@meter` changes what an unwritten unit counts; a written unit stays.

**Not known yet.** `?` in place of the unit (`tempo: 58 ?`) says the number
is known but not what it counts, as when a tempo comes from a source that
doesn't say. The chart is valid; apps SHOULD ask the person to confirm the
unit (for example by hearing both readings, or by tapping along) and then
write it in. A tool MUST NOT guess the unit of a tempo it imports in a
compound meter: it writes `?` instead.

A unit it can't read is a warning (see 13), and the tempo then counts the
meter's beat. A one-bar meter (`[m:N/D]`, see 11.2) doesn't change the tempo:
the eighth note keeps its length.

**One speed for every unit.** To compare, convert or play tempos, a tool
SHOULD turn each into eighth notes per minute: the number times 4 for `h`, 6
for `h.`, 2 for `q`, 3 for `q.`, 1 for `e`, 1.5 for `e.` and 0.5 for `s`
(`58 q.` is 174). This is for playback and display only: the file keeps the
tempo as written.

## 12. Numbers and letters

A renderer SHOULD be able to show a chart in either style.

1. Convert every chord to a scale degree relative to the current key. With
   `numbering: 6m`, numbers in a minor key count from its relative major (see
   3), and letters shown as numbers use the same count.
2. To show letters, apply the display key (the written key unless transposed).
   A transposed display moves key changes by the same interval.
3. Riff notes (see 7.1) convert the same way as chord roots.
4. Number display uses `-` for minor (`6-`), in every minor quality (`6m7`
   shows as `6-7`). Qualities that start with `maj` are not minor. Letter
   display uses `m` (`Em`).
5. Use flat spellings in keys of F, Bb, Eb, Ab, Db, Gb. Use sharps otherwise.
   A minor key spells like its relative major: Dm like F (flats), Em like G
   (sharps).
6. A transposed key takes its common name. Major: C, Db, D, Eb, E, F, F#, G,
   Ab, A, Bb, B. Minor: Cm, C#m, Dm, Ebm, Em, Fm, F#m, Gm, G#m, Am, Bbm, Bm.
7. **Transposing instruments.** Numbers are the same for every player, but a
   horn player reading letters reads them at written pitch. A renderer SHOULD
   offer letter views for Bb instruments (a major second above concert pitch:
   trumpet, tenor and soprano sax, clarinet), Eb instruments (a major sixth
   above: alto and baritone sax) and F instruments (a perfect fifth above:
   French horn). The player picks one, because a role such as `sax` doesn't
   say which instrument it is. Such a view is the chart shown in a display key
   moved by that interval, with key names as in rule 6: in `key: C`, a Bb
   instrument reads in D.

Degree to semitone (major scale): 1=0, 2=2, 3=4, 4=5, 5=7, 6=9, 7=11.
`b` lowers by one semitone, `#` raises by one.

## 13. Errors

A parser MUST NOT stop on bad input. It SHOULD:

- skip what it cannot read,
- report a warning with the line number,
- keep rendering everything else.

A warning carries the line it comes from (0 only when no line applies). The
order of warnings is not significant, and their wording is up to each parser.

## 14. Lyrics and rights

ChartDown is for structure, not for storing full lyrics. Quoted landmarks are
intended to be short (8 words at most, see 9), and parsers SHOULD warn above
that limit. Users are responsible for respecting the rights of
songwriters and publishers, and for checking their own license (for example
CCLI) before copying lyrics into any tool.

## 15. Grammar

This grammar uses ABNF (RFC 5234). Literal strings in quotes are
case-insensitive in ABNF; here they are **case-sensitive** unless a rule says
otherwise. A parser reads a file line by line, and trims spaces and tabs at
both ends of each line first. It drops a byte order mark and every carriage
return before that (2), so a line ends with `NL`, a line feed. The core rules
`ALPHA`, `DIGIT`, `WSP` and `DQUOTE` come from RFC 5234. `&section` means the
next line is a section line, without taking it.

**Lines**

```
file       = [ header ] *line
header     = "---" NL *( field NL ) ( "---" NL / &section )
field      = name *WSP ":" *WSP value / blank
name       = ( ALPHA / "_" ) *( ALPHA / DIGIT / "_" / "-" )   ; any case
line       = ( blank / comment / section / note / directive / row ) NL
NL         = %x0A                 ; LF; carriage returns are already gone
blank      = ""
text       = *( WSP / %x21-7E / UTF8-non-ascii )   ; anything on one line
value      = text
UTF8-non-ascii = %x80-10FFFF        ; any character above U+007F, as UTF-8
comment    = "//" text             ; only at the start of a line
section    = "##" *"#" *WSP text
note       = ">" [ " " ] ( md-note / text )
md-note    = "MD" [ 1*WSP [ passes *WSP ] [ roles ] ] *WSP ":" *WSP text   ; MD in any case
directive  = "@use" 1*WSP text [ 1*WSP count ]   ; directive names in any case
           / "@key" 1*WSP letter-root [ "m" ]
           / "@meter" 1*WSP 1*DIGIT *WSP "/" *WSP 1*DIGIT
           / "@tempo" 1*WSP tempo
tempo      = number [ *WSP beat-unit ]                    ; see 11.3
beat-unit  = ( "h" / "q" / "e" ) [ "." ] / "s" / "?"
```

Directive names are read in any case (`@Key`, `@TEMPO`). A line that starts
with `@` and is not one of these directives, or a directive with a value it
cannot read, is a warning (see 13). Any other line is a row, and a row before the first section is a
warning.

**Rows and bars**

```
row        = [ "|:" / "|" ] bar *( "|" bar ) [ ":|" *WSP [ count / "vamp" ] / "|" ]   ; vamp in any case
count      = 1*DIGIT *WSP "x" / "x" *WSP 1*DIGIT         ; x in any case
bar        = [ pickup ] [ meter ] [ ending ] *( token / cue / lyric )
pickup     = "[p:" number "]"
meter      = "[m:" 1*DIGIT *WSP "/" *WSP 1*DIGIT "]"
ending     = "[" 1*DIGIT *( ( "," / "-" ) 1*DIGIT ) "]"
cue        = "{" *WSP cue-body *WSP "}"
lyric      = DQUOTE *( %x20-21 / %x23-7E / UTF8-non-ascii ) DQUOTE
```

- A repeat count only follows `:|` or ends a `@use` line (5.2). Elsewhere, `x3`
  is a token that cannot be read (a warning).
- Pickup, meter and ending open their bar, in that order. Later in the bar
  they cannot be read.
- Cues and lyric landmarks can sit anywhere in a bar. Tokens are separated by
  spaces, and a riff `R[ ... ]` is one token.
- An empty bar between two `|` is ignored.

**Tokens and chords**

```
token      = "%%" / "%" / "=" / rest / riff / chord-tok
rest       = ( "x" / "X" ) [ ":" number ]
riff       = "R[" *WSP riff-note *( 1*WSP riff-note ) *WSP "]" [ ":" number ]
riff-note  = ( root / "x" ) [ ":" number ]
chord-tok  = [ "''" / "'" ] ( held / "(" held ")" ) [ ":" number ] *( ">" / "!" / "^" / "~" )
held       = chord / "<" chord ">"
chord      = root quality [ "/" root ]
root       = number-root / letter-root
number-root = [ "b" / "#" ] %x31-37               ; one digit, 1 to 7
letter-root = %x41-47 [ "b" / "#" ]               ; A to G, uppercase
quality    = *( ALPHA / DIGIT / "#" / "+" / "-" / "(" / ")" / "," / "°" / "ø" / "Δ" )   ; read as in 6
number     = 1*DIGIT [ "." 1*DIGIT ]
```

- After a letter, `b` or `#` belongs to the root (see 6).
- A token that fits none of these rules is a warning, and the rest of the bar
  is still read.

**Cues**

```
cue-body   = reserved / [ passes *WSP ] [ roles *WSP ":" *WSP ] text
           ; text with only ASCII signs is kept for later versions (9)
passes     = 1*DIGIT "x" *( *WSP "," *WSP 1*DIGIT "x" )
roles      = role *( ( "," / "/" / "&" / 1*WSP ) role )
role       = standard role name (see 4.1) / id declared in the instruments header
```

A cue whose text, compared without case, dots or spaces, is one of these words
is a reserved word, not a cue. A dynamic may also follow passes or roles
(`{2x drums: p}`, 9); the other reserved words stand alone.

| Kind | Words |
|---|---|
| Dynamics (9) | `pp`, `p`, `mp`, `mf`, `f`, `ff`, `cresc`, `decresc` |
| Tempo marks (9) | `rit`, `accel`, `a tempo` |
| Navigation (10.1) | `segno`, `coda`, `to coda`, `fine`, `D.S.`, `D.S. al Coda`, `D.S. al Fine`, `D.C.`, `D.C. al Coda`, `D.C. al Fine` |
| Feel (9) | `half time`, `double time`, `normal time` (hyphens ignored too) |

So `{D.S. AL CODA}`, `{ds al coda}` and `{D.S.al Coda}` are the same mark.

## 16. Roadmap

Ideas under consideration, not yet part of the format. Each can come in a 1.x
version without changing how a 1.0 chart reads (3):

- **Layers:** a separate file of MD notes that sits on top of a chart without
  changing it, anchored to sections and bars as 5.4 numbers them. Layers
  would be a companion spec of their own.
- **A `capo` header** for guitar players. Today a `capo:` line is kept as an
  unknown header name (3).

Decided, and not planned: hairpins with a syntax of their own (`{cresc}` and
`{decresc}` last until the next dynamic, 9), rehearsal marks (the section name
is the mark; a renderer may letter sections A, B, C), and key changes in the
middle of a row (`@key` changes the key from the next row, 11.1).

## 17. Changelog

- **1.0 (release candidate)** No change to the syntax: a 0.11 chart reads the
  same, with the same JSON form and canonical text, apart from the version
  `chartdown: 1.0`. The compatibility rules in 3 apply from here on. How the
  candidate becomes 1.0 is in 3.

- **0.11** Marks a band plays by: vamps (`:| vamp`, 10), accents (`4>`, 8),
  `^` for a stab (8),
  optional chords (`(5)`, 8), two-bar repeats (`%%`, 7), feel marks
  (`{half time}`, `{double time}`, `{normal time}`, 9) and dynamics for some
  players or one pass (`{drums: p}`, 9). Bar numbers are defined (5.4).
  Renderers offer letter views for Bb, Eb and F instruments (12). Changes in
  how a 0.10 chart reads: a quality with a sign outside 6's list (`1^7`,
  `1:2/3`) can't be read, where it passed through; `1^`, `1>` and `(5)` are
  marks; `{half time}`, `{double time}` and `{normal time}` are feel marks,
  not cues; `{drums: p}` and `{2x: f}` are dynamics, not cues; braces with
  only signs (`{<}`) are a warning, not a cue. JSON form: `accent`,
  `optional`, `repeat2`, `vamp`, `timeFeel` and `roleDynamics`.

- **0.10 clarifications** What MUST, SHOULD and MAY mean (BCP 14). Line
  endings and the byte order mark (2): a CRLF file reads the same as an LF
  file. What 1.0 will promise: a 1.x version only adds, and a chart with no
  warnings reads the same in every later 1.x (3). The grammar defines `NL`,
  `text`, `value` and `UTF8-non-ascii` (15). Charts read the same as before.

- **0.10** How an app writes ChartDown from the JSON form: the canonical text
  (Appendix C), so a chart built with a toolbar or a grid saves the same way
  in every app, reads back the same, and an editor can change a hand-written
  file without losing its comments. A `@key` just before `@use` now applies
  to the copy (5.2); in 0.9 the copy kept the key the section started in.
  Every other 0.9 chart parses the same.

- **0.9** A tempo can say what one beat is: `tempo: 58 q.`, `@tempo 87 q`,
  and `?` when it isn't known yet (11.3). Without a unit, 6/8, 9/8 and 12/8
  count the dotted quarter note; every other meter counts its bottom number,
  as before. Tempos can have decimals. JSON form: `rows[].tempoUnit` and
  `rows[].tempoEpm`. Every 0.8 chart parses the same; only what a tempo in
  6/8, 9/8 or 12/8 counts is now said.

- **0.8** A count on `@use` plays the copied section several times:
  `@use Bridge 2 3x` (5.2). JSON form: `sections[].times`. In 0.7 the count
  was read as part of the name, so the section was not found (a warning).
- **0.7** Chord quality vocabulary with canonical forms and aliases (6). The
  `numbering: 6m` header for minor keys counted from the relative major (3).
  A formal grammar (15). Directive names in any case. JSON form: `numbering`
  and `rows[].minor`.
- **0.6 clarifications** Conformance suite (Appendix B). Rules that were left
  open: a header with no closing line (3), unknown versions (3), unknown names
  in cues and role names in the JSON form (4.1), `@use` with its own rows
  (5.2), meter and tempo across sections (11.2, 11.3), minor qualities in
  number display, minor-key spelling and transposed key names (12), warning
  lines and order (13). Charts read the same as before.
- **0.6** Meter and tempo changes (`@meter`, `[m:N/D]`, `@tempo`, 11.2 and
  11.3), tempo marks (`{rit}`, `{accel}`, `{a tempo}`), cues and MD notes for
  one pass (`2x`, 9.1), repeat counts written `:| 3x` (`x3` still works),
  navigation marks (segno, coda, D.S., D.C., fine, 10.1), and the JSON form
  (Appendix A).
- **0.5** Pickup bars (`[p:N]`, 5.3). Partial rests (`x:beats`) and the rule
  that tokens without `:beats` share what is left of the bar (5.1). Sixteenth
  push (`''`). Unison riffs (`R[ ... ]`, 7.1).
- **0.4** New standard roles: saxophone (`sax`), trumpet (`tpt`), trombone
  (`tbn`), violin (`vln`). New `instruments` header to declare custom roles.
- **0.3** `chartdown` version header, `ccli` header removed, lyric landmarks
  limited to 8 words with a parser warning, roadmap updated.
- **0.2** MD notes per instrument, per-instrument bar cues, views, minor keys,
  `feel` header, `@key` key changes, beat-count checks, unknown-directive
  warnings.
- **0.1** First draft.

## Appendix A. JSON form

A tool that exchanges parsed charts as JSON SHOULD use this shape, so that
apps, converters and tests agree on what a chart means. Field order does not
matter. Producers MAY add fields, and consumers MUST ignore fields they do not
know.

```json
{
  "chartdown": "1.0",
  "meta": { "title": "Open Road", "key": "G", "tempo": "76" },
  "key": "G",
  "minor": false,
  "numbering": "1m",
  "sections": [
    {
      "name": "Chorus",
      "use": null,
      "times": null,
      "notes": [
        { "md": true, "roles": ["drums"], "passes": [2], "text": "Add the crash." }
      ],
      "rows": [
        {
          "key": "G", "minor": false, "meter": "4/4", "tempo": 76, "tempoUnit": "q", "tempoEpm": 152,
          "bars": [
            {
              "number": 1, "beats": 4, "pickup": false, "meter": null,
              "repeatStart": false, "repeatEnd": false, "times": null, "vamp": false,
              "ending": null,
              "dynamic": "mf",
              "roleDynamics": [ { "roles": ["bass"], "passes": [], "dynamic": "p" } ],
              "tempoMark": null, "timeFeel": "half", "nav": ["segno"],
              "cues": [ { "roles": ["drums"], "passes": [], "text": "in" } ],
              "lyric": "Take the open road",
              "items": [
                { "type": "chord", "root": "4", "degree": 5, "quality": "",
                  "bass": null, "bassDegree": null, "beats": 4,
                  "push": 0, "hold": false, "stab": false, "fermata": false,
                  "accent": true, "optional": false }
              ]
            }
          ]
        }
      ]
    }
  ],
  "playOrder": [ { "section": 0, "bar": 1, "pass": 1 } ],
  "warnings": [ { "line": 12, "message": "Can't read \"4zz\"" } ]
}
```

| Field | Meaning |
|---|---|
| `meta` | Every header field, as written (strings) |
| `key`, `minor` | Home key root and whether it is minor |
| `numbering` | `1m` or `6m`, from the header (see 3) |
| `sections[].use`, `times` | The section named by `@use`, and the count after it (see 5.2); `null` when there is none |
| `rows[].key`, `minor`, `meter`, `tempo` | Key, minor or not, meter and tempo in effect for the row (after `@key`, `@meter`, `@tempo`); `tempo` is the number as written, or `null` |
| `rows[].tempoUnit`, `tempoEpm` | The beat unit the row's tempo counts, written or from the meter (see 11.3), and that tempo in eighth notes per minute; both `null` with no tempo or with `?` |
| `bars[].number` | Bar number in its section, as 5.4 numbers it: 0 for a pickup, then 1, 2, ... |
| `bars[].beats` | Length of the bar in beats (see 5.1, 5.3, 11.2) |
| `bars[].meter` | The one-bar meter from `[m:N/D]`, or `null` |
| `bars[].times` | Total passes on the bar that ends a repeat, otherwise `null`. For a vamp, the passes the play order gives it (10) |
| `bars[].vamp` | `true` on the bar that ends a vamp (`:\| vamp`, 10) |
| `bars[].roleDynamics` | Dynamics for some players or for one pass (9): `{ "roles", "passes", "dynamic" }`, empty when there are none. `dynamic` holds the dynamic for everyone |
| `bars[].timeFeel` | A feel mark on the bar (9): `half`, `double` or `normal`, or `null` |
| `bars[].ending` | The passes written in `[ ]` on that bar (`[1, 2]`), or `null` |
| `bars[].nav` | Navigation marks, normalized: `segno`, `coda`, `tocoda`, `fine`, `ds`, `dsalcoda`, `dsalfine`, `dc`, `dcalcoda`, `dcalfine` |
| `cues[].passes`, `notes[].passes` | Passes from 9.1, empty for every pass |
| `items[].type` | `chord`, `rest` (`x`), `riff`, `repeat` (`%`), `repeat2` (`%%`) or `tie` (`=`) |
| `repeat2` `part` | `%%` gives two bars (5.4): the first holds `{ "type": "repeat2", "part": 1 }`, with the bar's cues and marks, and the second `{ "type": "repeat2", "part": 2 }` alone |
| `accent`, `optional` | Chord marks `>` and `( )` (8). `stab` is `true` for `!` and for `^` |
| `root`, `bass` | As written (number or letter) |
| `quality` | In its canonical form (see 6), or as written when it is not in the vocabulary |
| `degree`, `bassDegree` | Semitones above the row's tonic, 0 to 11 (see 12), whatever the numbering |
| `beats` | Share of the bar, after the rules in 5.1 |
| `push` | 0 none, 1 eighth (`'`), 2 sixteenth (`''`) |
| riff `notes` | `{ "root", "degree", "beats" }`, or `{ "rest": true, "beats" }` |
| `playOrder` | Bars in the order they are played, after repeats, endings and navigation (see 10 and 10.1). `section` is an index into `sections`, `bar` is a bar number |
| `warnings` | Every warning, with its line number (0 when it has none) |

## Appendix B. Conformance

The `conformance/` folder holds the official test cases: one file per section
of this spec, each case a short chart and what a correct parser makes of it.
A case checks the JSON form (Appendix A) of the chart. Cases for section 12
check the chords as shown in numbers or letters, and apply only to renderers.

Cases for Appendix C check the canonical text a writer makes of a chart, and
apply only to writers.

A parser conforms to this version when it passes every case for a parser. A
writer conforms when it also passes the cases for Appendix C.
`conformance/README.md` describes the format and how to run the cases against
any implementation.

## Appendix C. Writing ChartDown

An app that builds a chart without the text, for example with a toolbar or a
grid of bars, still saves it as ChartDown. It keeps the chart as its JSON form
(Appendix A) and writes the text from it. This appendix says how, so that every
app writes the same chart the same way: the **canonical text**.

A writer that follows it MUST meet two rules:

- **Round trip.** For a chart that parses with no warnings, reading the
  canonical text gives the same JSON form, except `chartdown` and
  `meta.chartdown` (C.1). Comments and spellings are not in the JSON form, so
  they are not kept (see C.6 to keep them).
- **Stable.** Writing the canonical text of a chart that is already canonical
  gives back the same text, character for character.

The text is UTF-8 with no byte order mark, a line feed (LF) at the end of
every line, no carriage returns, and no spaces at the end of a line. Lines are
written in this order: the header, a blank line, then each section, with a
blank line between sections.

### C.1 Header

The header is always written, between two `---` lines.

1. `chartdown:` first, with the version the writer writes, whatever `meta`
   says.
2. Then every other field in `meta`, as `name: value` with the value as it is
   in `meta`. The names of 3 come first, in the order of the table there
   (`instruments`, `title`, `artists`, `key`, `tempo`, `meter`, `feel`,
   `numbering`), then any other name in the order `meta` has it.

The writer reads `key`, `meter` and `tempo` from `meta` the way a parser does
(3, 11.2, 11.3), as the starting point for C.3.

```
---
chartdown: 1.0
title: Open Road
key: G
tempo: 76
---
```

### C.2 Sections and notes

A section is `## ` and its name, then its notes, each on its own line, in
order:

| Note | Written |
|---|---|
| Plain note | `> text` |
| MD note for everyone | `> MD: text` |
| MD note for some players | `> MD drums, bass: text` |
| MD note for one pass | `> MD 2x: text`, `> MD 1x,3x keys: text` |

Roles are written by their name in the JSON form (`everyone` is left out),
separated by `, `. Passes are written as in 9.1, separated by `,`.

A section with `use` is written as `@use` and the name, with the count when
`times` is not `null` (`@use Bridge 2 2x`), and none of its rows: they are a
copy. A section without `use` writes its rows (C.3, C.4).

### C.3 Key, meter and tempo

The writer keeps the key, meter and tempo a parser would have in effect,
starting from the header. Before each row of a section without `use`, it
writes, in this order, the directives that make them match the row:

- `@key` when the row's `key` or `minor` differs: `@key E`, `@key F#m`.
- `@meter` when the row's `meter` differs: `@meter 6/8`.
- `@tempo` when the row's `tempo` differs, or its `tempoUnit` differs from the
  unit the parser would count. The unit is left out when the row's
  `tempoUnit` is the beat of the row's meter (11.3), and written otherwise:
  `@tempo 87 q`, and `@tempo 58 ?` when the row has a `tempo` and a `null`
  unit.

The copied rows of a `@use` section keep the meter and tempo of the original
(5.2), so they don't change what the writer has in effect. Their key is the
key in effect at the `@use` line: when it differs, the writer writes the
`@key` just before `@use`, after the section's notes.

Numbers (tempos, beats, pickups) are written as decimals with no trailing
zeros and at most 3 decimal places: `76`, `74.5`, `1.5`.

### C.4 Rows and bars

Each row in the JSON form is one line. Bars are separated by ` | `, with no
`|` at the start or the end of the line, except for repeats:

- `|: ` at the start when the row's first bar has `repeatStart`.
- ` :|` at the end when its last bar has `repeatEnd`, then ` vamp` when it
  has `vamp`, or else ` 3x` when its `times` is not 2.

The second bar of a `%%` (`repeat2` with `part` 2) is part of the sign: it is
not written, and the first bar is written `%%` with its other parts.

Inside a bar, the parts are written in this order, separated by one space:

1. `[p:N]` for a pickup, with its `beats` as `N` (5.3).
2. `[m:N/D]` for a one-bar meter (11.2).
3. The ending, its passes separated by `,`: `[1]`, `[1,2]` (10).
4. The navigation marks that act at the start of the bar: `{segno}`, `{coda}`.
5. The dynamic: `{mf}`.
6. The tempo mark: `{rit}`, `{accel}`, `{a tempo}`.
7. The feel mark: `{half time}`, `{double time}`, `{normal time}`.
8. The dynamics for some players, in order, with roles and passes as cues
   have them: `{drums: p}`, `{2x: f}`.
9. The tokens (C.5).
10. The cues, in order (C.2 says how roles and passes are written):
    `{watch me}`, `{drums: in}`, `{2x: stop}`, `{2x drums: in}`.
11. The lyric landmark: `"Take the open road"`.
12. The navigation marks that act at the end of the bar: `{to coda}`, `{fine}`,
    and the jump, written `{D.S.}`, `{D.S. al coda}`, `{D.S. al fine}`,
    `{D.C.}`, `{D.C. al coda}` or `{D.C. al fine}`.

Navigation marks keep the order they have in `nav`, which is the order they
were written in, so the text reads back the same (items 4 and 12 only say
where in the bar each one goes).

```
|: {segno} {mf} 1 4 {drums: in} "Take the open road" | 5 :| 3x
```

### C.5 Tokens and beats

| Item | Written |
|---|---|
| `chord` | Push (`'` or `''`), `(` when it is optional, the chord in `< >` when it is a hold, `)` when it is optional, `:beats` (below), then `>` for an accent, `!` for a stab (also when it was written `^`) and `~` for a fermata: `'4:2!`, `<1>~`, `(5)`, `4>~` |
| chord itself | `root`, `quality` (in its canonical form, 6), `/` and `bass` when there is one: `6m7`, `1/3`, `Bbmaj7/D` |
| `rest` | `x`, with `:beats` (below) |
| `riff` | `R[ ` notes separated by spaces ` ]`, then `:beats` (below). A note is its `root`, or `x` for a rest, with `:beats` (below) |
| `repeat`, `repeat2`, `tie` | `%`, `%%`, `=` |

**Which beats are written.** In a bar, chords, rests and riffs share its
beats. The writer writes `:beats` on some of them so that a parser gets the
same shares back (5.1):

1. If the shares don't add up to the bar's `beats`, every one is written.
2. Otherwise, the writer leaves out one group of equal shares and writes the
   rest. The group left out is the one with the most items. On a tie, it is
   the group whose share can't be written in 3 decimal places (a third of a
   beat), and then the group of the earliest item.

So a bar of one chord, or of chords that share it evenly, has no `:beats`:
`1`, `1 4`, `1 4 5`. `1! x:3` is written as it is, `1:3 4:1` is written
`1 4:1`, and `1:2 4 5 6` keeps its `:2`. The notes of a riff follow the same
rule, inside the riff's own beats.

### C.6 Editing a file someone wrote

A person may write a chart by hand and then edit it in an app, or the other
way round. The JSON form doesn't keep their comments, their spellings (`-7`,
`:| x3`) or their line breaks between notes and rows, so an editor that
rewrote the whole file would lose them. An editor that changes a file it
opened SHOULD instead:

- keep every line the change doesn't touch, as it was;
- rewrite only the lines it changes, each in its canonical form: the row of a
  changed bar, a changed note, a changed header field;
- write new lines (a new row, note, section or field) in their canonical form,
  at the place C.1 to C.4 give them.

A file written this way reads the same as the edited chart. Writing the whole
file in canonical form is always allowed, for example when the person asks to
tidy it.
