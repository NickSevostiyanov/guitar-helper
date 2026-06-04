# Guitar Fretboard Helper

> Conjured entirely from laziness and a few well-placed prompts — built with AI, zero regrets.

*Explanation written by Claude Code:*

---

> A single HTML file. No install. No server. Open it in a browser and play.

Built for Nick's Yamaha Eterna EF-31 — works for any guitar.

**[github.com/NickSevostiyanov](https://github.com/NickSevostiyanov)**

---

```
        |-----|-----|-----|-----|-----|
   e ---|-----|--F--|--F#-|--G--|--G#-|---
   B ---|-----|--C--|--C#-|--D--|--D#-|---
   G ---|--G#-|--A--|--A#-|--B--|--C--|---
   D ---|--D#-|--E--|--F--|--F#-|--G--|---
   A ---|--A#-|--B--|--C--|--C#-|--D--|---
   E ---|--F--|--F#-|--G--|--G#-|--A--|---
        |--1--|--2--|--3--|--4--|--5--|
```

---

## What it does

Click notes on a visual guitar fretboard. It detects the chord, shows you
every possible chord match, draws a diagram for each one, and plays the
chord through your browser with a synthesized sound that matches the guitar
style you picked.

Everything runs in a single HTML file. No frameworks, no server, no internet
required after download.

---

## Features

- **Visual fretboard** — High E at top, Low E at bottom (player's view).
  Note names shown in every cell. Realistic fret wires, string lines, and
  inlay dots.

- **6 guitar styles** — Each changes the whole look of the page:
  - Yamaha Eterna EF-31 (Acoustic) — warm wood tones, Palatino serif
  - Fender Stratocaster — cool grey/blue, maple neck colour
  - Gibson / Epiphone Les Paul — near-black with gold frets
  - Fender Telecaster — cream, Courier New typewriter font
  - Gibson Flying V — full black, Impact font, red accents
  - Gibson SG — cherry red, Georgia serif

- **10 tunings** — Standard, Drop D, Drop C, Drop B, Open G, Open D,
  Open E, DADGAD, half step down, full step down.

- **Manual tuning** — Enter any note per string. Validates input — letters
  A through G with optional `#` or `b` only. Rejects anything else.

- **Chord detection** — Tries all 12 root notes against 25 chord patterns.
  Returns every match ranked by coverage and complexity.

- **Chord diagrams** — Black and white chord boxes for your voicing and
  every matched chord. Hover a match to highlight its diagram.

- **Play chord audio** — Synthesized plucked string sound via Web Audio API.
  Each guitar style has a different harmonic profile and decay:
  - Acoustic: warm harmonics, reverb, 2.8s decay
  - Single coil: bright and crisp, 2.0s decay
  - Humbucker: darker and fatter, 2.5s decay
  - High gain: waveshaper distortion, 3.5s sustain

---

## How to use it

**1. Open `guitar-helper.html` in any browser.** Double-click it. That's it.

**2. Select a guitar style** from the first dropdown. The whole page
   re-themes instantly.

**3. Select a tuning** from the second dropdown, or click **Manual** to
   type in your own tuning note by note.

**4. Click fret cells** to place finger markers. Click again to remove.
   The board shows High E (string 6) at the top and Low E (string 1) at
   the bottom — same as looking down at your guitar while you're playing.

**5. Read the chord analysis** — appears automatically once 2+ notes are
   placed. Shows simplest match, most specific match, and all matches.

**6. Read the chord diagrams** — your exact voicing is shown, plus a
   diagram for every chord in the matches list.

**7. Play it** — click any ▶ button or click a diagram to hear the chord.

---

## Chord detection explained

When you place notes, the app collects the unique pitch classes (e.g. E, G#, B)
and runs them through this logic:

```
  Notes placed: E + G# + B

  For every root (C, C#, D ... B) x every pattern (major, minor, dim ...):
    compute which notes the chord needs
    check if all of them are present in what you played
    score by coverage = notes matched / notes played

  E major  [0, 4, 7] from root E = E, G#, B  → all present → 100% coverage
  E minor  [0, 3, 7] from root E = E, G,  B  → G# ≠ G      → no match
  E5       [0, 7]    from root E = E, B       → subset match → 67% coverage

  Sort: highest coverage first, then simplest chord first.
```

Coverage ratio is the key — a chord that explains 100% of your notes ranks
above one that only explains 67%.

---

## Note reference — standard tuning

```
  String 6 (High E):  E   F   F#  G   G#  A   A#  B   C
  String 5 (B):       B   C   C#  D   D#  E   F   F#  G
  String 4 (G):       G   G#  A   A#  B   C   C#  D   D#
  String 3 (D):       D   D#  E   F   F#  G   G#  A   A#
  String 2 (A):       A   A#  B   C   C#  D   D#  E   F
  String 1 (Low E):   E   F   F#  G   G#  A   A#  B   C
                     Nut  1   2   3   4   5   6   7   8
```

---

## Chord diagram legend

```
  ╭───────────╮
  │ X  ○      │   X = mute this string
  ├───────────┤   ○ = play open (unfretted)
  │    ●   ●  │   ● = press here
  ├───────────┤
  │    ●   ●  │   A number to the left (e.g. 5fr)
  ├───────────┤   means the box starts at that fret,
  │  ●        │   not at the nut.
  ├───────────┤
  │           │   A thick rounded bar across strings
  ╰───────────╯   = barre chord.
```

---

## Files

```
  guitar helper/
  ├── guitar-helper.html    ← entire app, one file
  └── README.md             ← this file
```

---

## Author

**Nick Sevostiyanov**
[github.com/NickSevostiyanov](https://github.com/NickSevostiyanov)

Built for personal use on a Yamaha Eterna EF-31 classical acoustic guitar.

---

```
  ♩  ♪  ♫  ♬   strum it   ♬  ♫  ♪  ♩
```
