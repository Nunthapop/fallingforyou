# ABOUT YOU // LYRIC CODE

**A reusable CRT code-editor lyric visualizer engine in vanilla JavaScript and CSS, configured for "About You" by The 1975.**

Engine originally built by [evyarcvs](https://github.com/evyarcvs) · Configured for *"About You"* (*Being Funny in a Foreign Language*).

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

## Overview

**Lyric Code** turns timestamped LRC lyrics into live-typed JavaScript inside a monochrome 3D perspective CRT monitor — complete with human keystroke hesitation, adjacent-key QWERTY typos that pause and backspace themselves, a live-filtering IntelliSense popup populated with song-themed decoys, a floating 3D background photo with depth parallax, a reactive backlit mechanical keyboard, depth-of-field line blur, chromatic aberration trauma shakes, and an interactive post-song terminal sequence before CRT power-down.

Zero frameworks. Zero npm packages. Runs directly from `file://` or any static host.

### Engine Capabilities

- **Procedural AST-Style Lyric Transpiler:** Converts plain lyric lines on the fly into five rotating JavaScript syntactic forms (method calls, object literals, arrow/block bodies, `if (...) return` guards, and `const ... = await` statements) with syntax-highlighted tokens.
- **Humanized Keystroke & Typo Simulation:** Computes deterministic uneven inter-key intervals (`hash(i, j)`), pauses before delimiters, occasionally hits a physical QWERTY neighbor key with a wavy lint underline, pauses in realization, presses `Backspace`, and corrects the token before the next timestamp.
- **3D Perspective Camera, Floating Photo & CRT Optics:** Smoothly interpolates across seven cinematography presets (`standard`, `close`, `wide`, `dutch`, `side`, `far`, `warm`) with a drifting 3D `bgPhoto` background layer, trauma-driven rotational shake, split `drop-shadow` chromatic aberration, scanline moire, animated SVG film grain, and drifting foreground lens bokeh.
- **Dual-Mode Beat Synchronization & Audio Fades:** Drives camera punches, background photo glow, and keyboard underglow from precomputed drum hit maps (`beats` + quarter-note `pulse`) or live Web Audio FFT bass analysis (`AudioContext` + `AnalyserNode`), with smooth `fadeIn` and `fadeOut` envelopes.
- **Clock Fallback:** Runs the full choreography cleanly on `performance.now()` when no audio file is present, and locks onto `HTMLAudioElement.currentTime` automatically when audio is supplied.

---

## Architecture

```mermaid
flowchart LR
    subgraph INPUT["Song Definition (window.SONG)"]
        CFG["Palette, Tabs, Theme Words, Decoys, bgPhoto"] --> ENG["Lyric Code Engine (lyric-code.js)"]
        LRC["Inline LRC / lyrics.lrc / LRCLIB API"] --> PARSE["LRC Parser + Offset"]
    end

    subgraph COMPILER["Procedural Code & Keystroke Planner"]
        PARSE --> AST["toCode() JS Token Generator"]
        AST --> TYPO["keySteps() QWERTY Neighbor Typos + Timing"]
    end

    subgraph LOOP["60 FPS Frame Loop (requestAnimationFrame)"]
        TYPO --> SYNC["Hybrid Clock (Audio currentTime or Perf Timer)"]
        ENG --> SYNC
        SYNC --> DOM["Token Renderer + Decoy Autocomplete + Minimap"]
        SYNC --> CAM["3D Perspective Camera + Floating Photo + Trauma"]
        SYNC --> KB["Backlit 3D Mechanical Keyboard + Heartbeat HUD"]
        SYNC --> TERM["Post-Song Terminal Script + CRT Power-Off"]
    end
```

---

## Quick Start

### 1. Run Locally

```bash
git clone https://github.com/Nunthapop/fallingforyou.git
cd fallingforyou
```

Open `songs/about-you/index.html` (or the root `index.html`, which redirects to `songs/about-you/`) directly in your browser — no local server is required for visual playback or local `file://` audio:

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

Click or press any key at the `$ node about_you.js` prompt to boot the CRT sequence. To run with synced sound, place your audio file in `songs/about-you/` or drag and drop an `.mp3` anywhere onto the browser window before or during playback.

---

## Supplying Audio

Copyrighted audio files (`*.mp3`, `*.wav`, `*.m4a`, `*.flac`, `*.ogg`, `*.aac`) are intentionally excluded from this repository via `.gitignore`.

The **About You** sequence is timed to the bridge/hook excerpt (`2:58.64` to `3:34.39` of the `5:26` studio recording of *"About You"* by The 1975, with a `3.5s` fade-in and `9.5s` ending fade-out). Supply your own legally obtained audio using either method:

1. **Local file placement:** Save the full studio track as `songs/about-you/The 1975 - About You (Official).mp3` and open `songs/about-you/index.html` (tweak `offset` in `window.SONG` if your audio feels slightly early or late).
2. **Live drag-and-drop:** Drag any `.mp3`, `.wav`, `.m4a`, or `.ogg` file directly onto the open browser tab at any point.

---

## Controls & URL Parameters

| Input | Action |
| :--- | :--- |
| `Click` / `Any Key` | Dismiss initial `$ node about_you.js` gate and trigger CRT boot sequence |
| `Space` | Pause or resume audio and typing timeline |
| `Left Arrow` / `Right Arrow` | Seek backward or forward by `5` seconds |
| `R` | Restart from the `2:58.64` (`178.64s`) CRT lead-in |
| `F` | Toggle browser fullscreen |
| `Drag & Drop Audio File` | Attach local audio on the fly and sync to current timestamp |
| `?t=192` *(URL query)* | Jump immediately to `3:12` (skips CRT boot animation) |

---

## Project Structure & Adding Songs

```text
fallingforyou/
├── index.html                                           # Root entry redirect -> songs/about-you/
├── engine/
│   ├── lyric-code.css                                   # 3D CRT, floating photo, editor theme, keyboard
│   └── lyric-code.js                                    # LRC-to-JS transpiler, typo planner, camera rig, audio sync
├── songs/
│   ├── about-you/
│   │   ├── index.html                                   # Active song: window.SONG config, beat map, ending script, LRC
│   │   └── ab67616d0000b2731f44db452a68e229650a302c.jpg # Floating background cover photo
│   └── fallingforyou/
│       └── index.html                                   # Original "fallingforyou" song configuration
├── .gitignore                                           # Excludes copyrighted audio formats and OS/editor clutter
└── LICENSE                                              # MIT License
```

### Creating Another Song

1. Create a new folder under `songs/<track-name>/index.html` linking `../../engine/lyric-code.css` and `../../engine/lyric-code.js`.
2. Define `window.SONG` before loading `lyric-code.js`:
   - `title`, `artist`, `tabs`, `file`, and `colors` (`accent`, `cursor`, `keys`, `glow`).
   - Optionally configure `bgPhoto` (`{ src, opacity, blur, grayscale, x, y, size }`) for a 3D floating background photo.
   - Provide lyrics via inline `lrc: "..."`, a sibling `lyrics.lrc` file, or `lrclib: { artist, track }` for automatic synced-lyric lookup from `lrclib.net`.
   - Configure `kinds` to trigger chromatic glitches, warm glows, BPM spikes, or lens bokeh bursts whenever specific theme words are typed.
   - Optionally define `ending` (`mood: "happy" | "sad"` and `script: [...]`) for a post-track terminal sequence, along with `fadeIn`, `fadeOutAt`, and `fadeOut`.

---

## License

Engine and project code are released under the [MIT License](./LICENSE) by [ryo-builds](https://github.com/evyarcvs). Song lyrics, album artwork, and audio belong to their respective rights holders.
