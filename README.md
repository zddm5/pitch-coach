# Pitch Coach

**▶ Live app: [zddm5.github.io/pitch-coach](https://zddm5.github.io/pitch-coach/)**

A vocal practice app that runs entirely in the browser. Find your range and voice type, practise notes with a live pitch trail, sing along with a song, and get a breakdown of where your takes go sharp, flat or off.

Audio never leaves your device, and there's no account, server or install. Practice history is saved only in the browser you use.

---

## What it does

**Find your voice**
- **Range test:** hold each note and the app finds your lowest and highest notes. It tolerates wobble, vibrato and short dropouts.
- **Voice type:** places you on a voice chart (male and female types) and sets the octave to match.
- **Falsetto test:** finds where your voice flips, and the top and bottom of your falsetto.
- **Singer match:** suggests singers and songs that fit inside your range.

**Practise**
- **Reference notes:** play a target note, then sing it with a live pitch trail showing how close you are.
- **Scored runs:** sing a sequence of notes and get a score for each one.
- **Key and speed:** transpose by octave or key, slow a song down to 50–90%, and loop an A–B section.

**Sing with a song**
- Load an isolated vocal track (WAV, MP3 or M4A) and record your take over it.
- **Take graph:** your pitch against the song's while you listen back, with missed notes boxed and problem spots marked on the slider.
- **Problems list:** every off note in the take, sortable by *Most off*, *Highest* or *Longest*. Each one jumps straight to that moment in your take or in the song.

**Analyse a recording**
- Record yourself or upload a file to get a pitch graph, in-tune %, sharp/flat tendency, drift, vibrato and a list of held notes.
- Works out the voice type a recording sits in, and how it fits your range.
- Filters out stray sounds (loudness gate, isolated far-off notes, blips) and fixes common octave misreads from breathy voices and phone mics.

**Track progress**
- Keeps a history of your runs and takes per song, so you can see improvement over time.

---

## How it works

| Part | Approach |
|---|---|
| Pitch detection | **YIN** algorithm on live microphone input (Web Audio API), with octave-error correction |
| Recording | `MediaRecorder` for takes; uploaded files decoded in the browser |
| Note logic | Notes count toward your range only after more than 1.5 s total; brief far-off notes are flagged, not counted |
| Storage | `localStorage`, on-device only |
| Delivery | One self-contained `index.html`, hosted on GitHub Pages |

Built for phones as well as desktop. On iPhone it plays through the loudspeaker when the mic is off and releases the mic after each run. Keyboard: **Space** plays/pauses, **Esc** stops.

---

## Use it

Open the [live app](https://zddm5.github.io/pitch-coach/), allow microphone access, and start with **Start range test**. Headphones help when singing over a song.

## Also here: Chord line

**▶ [zddm5.github.io/pitch-coach/chords](https://zddm5.github.io/pitch-coach/chords/)**

Makes guitar and piano backing tracks. Type a line of chords, set the beats, time signature and speed, and play along. Suggests scales to play over your chords, on a guitar neck or piano. Changes key, shows guitar and piano shapes, saves songs in your browser and exports MP3. Code is in [`chords/`](chords/).

---

## Licence

© 2026 zddm5. All rights reserved. This code is not open source: you may use the hosted app for personal practice, but you may not copy, redistribute, modify or sell it without written permission. See [LICENSE](LICENSE). The instrument samples, MP3 encoder and font used by Chord line belong to their authors: see [third-party credits](chords/THIRD-PARTY.md).
