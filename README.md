# Guitar Fretboard Helper

> Conjured entirely from laziness and a few well-placed prompts — built with AI, zero regrets.

*Explanation written by Claude Code:*

---

> A single HTML file. No install. No server. Just open it in a browser and start playing.

Built for Nick's Yamaha Eterna EF-31 — works for any guitar.

**[github.com/NickSevostiyanov](https://github.com/NickSevostiyanov)**

---

![Main interface](screenshots/main-webpage.png)

---

## What is this?

It's a guitar tool that runs entirely in your browser — no app to install, no account to make, nothing to pay for. Just download the HTML file, double-click it, and it opens.

You click on the fretboard where your fingers go, and it tells you what chord you're playing. It shows you a diagram of that chord, lists every possible chord it could be, and can even play the sound back to you — tuned to whichever guitar style you pick.

That's it. Simple as that.

---

## What can it do?

- **Click to place notes** — tap any cell on the fretboard to mark a finger position. Tap again to remove it.

- **Chord detection** — the moment you place 2 or more notes, it figures out every chord that fits what you played and ranks them from best match to loosest.

- **Chord diagrams** — shows you a clean black-and-white box diagram for your exact finger positions, plus one for every chord in the matches list. Hover over a chord name to highlight its diagram.

- **Play the sound** — hit the play button and it synthesizes the actual sound of that chord through your browser speakers, matched to the guitar style you chose.

- **6 guitar styles** — each one changes the whole look and sound of the page:
  - Yamaha Eterna EF-31 (Acoustic) — warm wood look, soft reverb
  - Fender Stratocaster — cool grey/blue, bright crisp tone
  - Gibson / Epiphone Les Paul — near-black with gold, fat humbucker sound
  - Fender Telecaster — cream and typewriter-style font, twangy tone
  - Gibson Flying V — full black with red, heavy distorted sound
  - Gibson SG — cherry red, dark humbucker tone

- **10 preset tunings** — Standard, Drop D, Drop C, Drop B, Open G, Open D, Open E, DADGAD, half step down, full step down.

- **Manual tuning** — type in any note for any string if your guitar is tuned to something unusual. It validates what you type so you can't enter gibberish.

---

## How to use it

**1. Open the file** — just double-click `guitar-helper.html`. It opens in your browser like a webpage.

**2. Pick a guitar style** — use the dropdown at the top. The whole page changes look and the audio changes sound to match.

**3. Pick a tuning** — use the second dropdown. If you're in a weird tuning, click **Manual** and type in each string's note yourself.

**4. Click the fretboard** — tap any box on the fretboard where your fingers go. The fretboard is laid out the same way you'd look down at your guitar while playing — high E string at the top, low E at the bottom. Each box already shows the note name so you always know where you are.

**5. See the chords appear** — as soon as you've placed 2 or more notes, the chord analysis shows up below the fretboard. It lists every chord your notes could form, ranked by how well they fit.

![Telecaster with notes placed and chord analysis showing](screenshots/telecaster-webpage.png)

*Example above: notes placed on the fretboard, chord matches and diagrams appear automatically below.*

**6. Read the diagrams** — scroll down to see chord box diagrams for every match. Hover over a chord name in the list to highlight the matching diagram.

**7. Hit play** — click the play button (▶) next to any chord to hear it.

---

## Understanding the chord diagrams

```
  ╭───────────╮
  │ X  ○      │   X = don't play this string
  ├───────────┤   ○ = play it open (no finger needed)
  │    ●   ●  │   ● = press here
  ├───────────┤
  │    ●   ●  │   A number to the left (e.g. 5fr)
  ├───────────┤   means the diagram starts at that fret,
  │  ●        │   not at the nut of the guitar.
  ├───────────┤
  │           │   A thick bar across strings
  ╰───────────╯   = barre (one finger covers all those strings).
```

---

## How chord detection works

When you place notes, the app grabs the unique note names from what you clicked (for example: E, G#, B) and checks them against every possible chord — all 12 musical roots multiplied by 25 chord types. That's 300 combinations tested instantly.

Each combination gets a score based on how much of what you played it can explain:

```
  Notes placed: E + G# + B

  E major needs: E, G#, B  → all three match → 100% — perfect fit
  E minor needs: E, G,  B  → G# doesn't match G → no match
  E5    needs: E, B        → two out of three → 67% — partial fit

  Results sorted: best coverage first, simplest chord first.
```

So if you only played two notes that could be a power chord (E5), it'll show that — but it'll also show every other chord those two notes could belong to.

---

## Note reference — standard tuning

In case you want to know where every note sits on the neck:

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

## Files

```
  guitar helper/
  ├── guitar-helper.html    ← the entire app, one single file
  ├── screenshots/          ← images used in this readme
  └── README.md             ← this file
```

---

## More screenshots

Gibson SG style with manual tuning open:

![Gibson SG with tuning panel](screenshots/GibsonSG-tuning-example.png)

Flying V style — A Hard Day's Night chord:

![Flying V with chord](screenshots/FlyingV-harddaysnight.png)

---

## Author

**Nick Sevostiyanov**
[github.com/NickSevostiyanov](https://github.com/NickSevostiyanov)

Built for personal use on a Yamaha Eterna EF-31 classical acoustic guitar.

---

**AI != music**

<sub><em>I believe AI is a powerful tool that can do great (and bad) things. However, I must state that I am firmly against incorporating AI with music. It goes completely against the art form — any and all music creation that involves AI in the process (other than help setting up gear, techniques, recording/mixing software, etc.) is NOT what music is inherently existing for. I state that to dismiss any belief that I use AI as inspiration for any music I create. That is a solid and never-changing opinion I will hold forever.</em></sub>
