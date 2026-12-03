# ABOUT YOU // LYRIC CODE

A monochrome CRT code-editor lyric visualizer for **"About You"** by **The 1975** (*Being Funny in a Foreign Language*) — **forked and adapted from [ryo-builds (`evyarcvs/fallingforyou`)](https://github.com/evyarcvs/fallingforyou)**, changing the featured song from *"fallingforyou"* to *"About You"*.

```text
  about_you.js *   robbers.ts   falling_for_you.css   somebody_else.md
  --------------------------------------------------------------------
   1  /** about_you.js · The 1975 //
   2  import { you } from "./being funny in a foreign language";
   3  // TODO: do you think i have forgotten?
   7 > if ( that.made === "my_heart" ) return surrender;█
                      +---------------------------------+
                      | abc  surrender           string |
                      | f    somebody_else           fn |
                      | <>   something_bout_you     var |
                      +---------------------------------+
  --------------------------------------------------------------------
  * 88 bpm   0 forgotten   Ln 7, Col 50   about_you.js · ryo-builds
```

---

## About This Adaptation

This repository is a fork of [evyarcvs/fallingforyou](https://github.com/evyarcvs/fallingforyou) (keeping the forked repo name `fallingforyou`), adapted to run **"About You"** by **The 1975** as the main experience instead of *"fallingforyou"*.

### What Changed in This Fork

- **New Featured Song (`songs/about-you/`):** Swapped the root redirect (`index.html`) from `songs/fallingforyou/` to `songs/about-you/`, choreographing the bridge & hook (`2:58.64` -> `3:34.39`) with custom beat hits, quarter-note pulse, theme keywords (`remember`, `heart`, `miss`, `never`, `about`, `letgo`), song-specific autocomplete decoys, and a melancholic terminal ending (`? do you think i have forgotten? (y/N)` -> `> never`).
- **Monochrome Aesthetic:** Restyled accents, glitches, highlights, status indicators, and keyboard backlight into a stark black-and-white palette inspired by *Being Funny in a Foreign Language*.
- **Floating 3D Background Photo (`bgPhoto`):** Extended the engine with an optional floating 3D background photo layer featuring sinusoidal drift, 3D tilt, camera-cut depth parallax, beat-reactive glow, and ending fade-out.
- **Smooth Audio Envelopes:** Added configurable `fadeIn`, `fadeOutAt`, and `fadeOut` envelopes (`3.5s` fade-in and `9.5s` fade-out) plus custom `typePace` pacing.

No frameworks, bundlers, or dependencies — runs straight from `file://` or any static host.

---

## Running Locally

```bash
git clone https://github.com/Nunthapop/fallingforyou.git
cd fallingforyou
```

Open `index.html` (which redirects to `songs/about-you/`) or `songs/about-you/index.html` directly in any modern browser:

```powershell
# Windows PowerShell
Start-Process .\songs\about-you\index.html
```

```bash
# macOS
open songs/about-you/index.html

# Linux
xdg-open songs/about-you/index.html
```

Click or press any key at the `$ node about_you.js` prompt to boot the CRT sequence.

---

## Adding Audio

Audio files (`*.mp3`, `*.wav`, `*.m4a`, `*.flac`, `*.ogg`, `*.aac`) are gitignored and not included in this repository.

To watch **"About You"** with synced sound (`5:26` studio version, starting at `2:58.64`):

1. **Local file:** Place your legally obtained MP3 at `songs/about-you/The 1975 - About You (Official).mp3` and open `songs/about-you/index.html` (adjust `offset` in `window.SONG` if your audio timing differs slightly).
2. **Drag & drop:** Drop any `.mp3`, `.wav`, `.m4a`, or `.ogg` file onto the browser window before or during playback.

---

## Controls & URL Query

| Input | Action |
| :--- | :--- |
| `Click` / `Any Key` | Dismiss `$ node about_you.js` gate and boot CRT |
| `Space` | Pause / resume playback and typing |
| `Left` / `Right` | Seek backward / forward `5` seconds |
| `R` | Restart from `2:58.64` (`178.64s`) |
| `F` | Toggle fullscreen |
| `Drag & Drop Audio` | Load and sync an audio file live |
| `?t=192` | Jump straight to `3:12` (skips CRT boot animation) |

---

## Project Layout

```text
fallingforyou/
├── index.html                                           # Redirects to songs/about-you/
├── engine/
│   ├── lyric-code.css                                   # CRT shell, floating bgPhoto, editor & keyboard styles
│   └── lyric-code.js                                    # Lyric transpiler, typing/typo engine, 3D camera & audio sync
├── songs/
│   ├── about-you/
│   │   ├── index.html                                   # Active song: "About You" config, beats, LRC, ending
│   │   └── ab67616d0000b2731f44db452a68e229650a302c.jpg # Floating background photo
│   └── fallingforyou/
│       └── index.html                                   # Original upstream song from ryo-builds
├── .gitignore                                           # Excludes audio files and OS/editor clutter
└── LICENSE                                              # MIT License (Copyright ryo-builds)
```

---

## Credits & License

- **Original project & Lyric Code engine:** [ryo-builds (`evyarcvs/fallingforyou`)](https://github.com/evyarcvs/fallingforyou), released under the [MIT License](./LICENSE).
- **Song adaptation:** Adapted to **"About You"** by The 1975 with monochrome styling, audio fade envelopes, and a 3D floating background photo layer.
- Song lyrics, audio, and cover photography belong to **The 1975** and their respective rights holders.
