# Reaction Timer

A precise, accessible reaction-time game with an animated Three.js background.
Wait for the signal, react as fast as you can, and see your time in milliseconds.

**▶ Live demo:** https://8kjrbvm67q-dot.github.io/reaction-game/

![Reaction Timer gameplay](docs/demo.gif) <!-- record a short GIF and save it as docs/demo.gif -->

The whole game is **one self-contained `index.html`**: plain HTML, CSS and vanilla JavaScript (an ES module). There is no framework, no bundler and no build step.

---

## How to play

1. Press **Start**, or press <kbd>Space</kbd> / <kbd>Enter</kbd>.
2. The panel turns **amber**: *Wait for it…*
3. After a random 2–5 seconds it turns **teal** and says **“Click now!”**
4. Click, tap, or press <kbd>Space</kbd> / <kbd>Enter</kbd> as fast as you can.
5. Your reaction time appears in milliseconds, with a verdict and a comparison to your personal best.

If you press too early, you see **“Too early!”**. Nothing is recorded, and the round restarts automatically.

## Features

- **Full game loop:** start → random wait → signal → result → *Try again*.
- **False-start detection:** a press before the signal never counts as a score.
- **Input hygiene:** key repeats, multi-touch, right clicks and late “ghost” signals are ignored. A short lock after each result stops a double tap from skipping it.
- **Stats:** personal best, average of the last 5 attempts, number of attempts, and your last 5 results. All of it is saved in `localStorage`. *Clear history* asks for a second click to confirm.
- **Verdicts:** *Lightning fast* (< 180 ms), *Excellent*, *Great*, *Good*, *Keep practicing* (≥ 350 ms).
- **A 3D background that reacts to the game** (12–18 floating low-poly shapes):

  | State | What the scene does |
  |---|---|
  | `idle` | calm, slow drift in muted tones |
  | `waiting` | amber glow, slower movement with a slight tremble |
  | `ready` | teal flash, shapes pulse outward |
  | `tooEarly` | coral camera shake |
  | `result` | celebratory burst, stronger and teal for a new personal best |

  The scene also follows the mouse with a subtle parallax on desktop.
- **Mouse, touch and keyboard** support, responsive from small phones to large screens.
- **Accessible:** every state has large text as well as colour, there are ARIA live announcements and visible focus styles, and `prefers-reduced-motion` turns the 3D scene into a still frame.
- **Graceful fallback:** if WebGL 2 or the CDN is unavailable, a CSS background is shown and the game works exactly the same.

## Key technical decisions

### `performance.now()` instead of `Date.now()`
`Date.now()` is wall-clock time. It can jump when the system clock syncs, and browsers often round it. `performance.now()` is monotonic and sub-millisecond, which is what you need to measure an interval.

For the press itself, the game uses the input event’s own `event.timeStamp`. It shares the same clock and records when the press *happened*, not when the handler got to run.

### The timer starts inside `requestAnimationFrame`
A `setTimeout` firing does not mean the signal is on screen. The screen only changes at the next paint. When the random delay ends, the game requests one animation frame. Inside it, the game takes the timestamp and updates the page, so the clock starts in the same frame that paints “Click now!”.

Two more details protect that frame:
- The panel has **no CSS transition into the `ready` state**, so the signal is fully visible immediately instead of fading in.
- A press stamped *before* the signal frame counts as a false start, even if its handler runs afterwards.

### An explicit state machine
The game has five states: `idle → waiting → ready → result`, plus `tooEarly`. A pure `transition(state, event)` function decides every move, and it returns the *same object* when an event is not valid in the current state. That one rule turns double taps, key repeats and late signals into no-ops.

All timers and frames are created in one controller and cancelled on every state change, so a stale timeout can never fire a ghost signal.

### Three.js stays out of the timing path
The 3D scene only *listens* to state changes. It never reads input or controls the game, and it runs its own animation loop. On each state change the page text updates first and the scene second.

Three.js is loaded with a dynamic `import()` after the game is already playable. A slow CDN, a missing GPU or a lost WebGL context can only remove the background, never break the game.

Performance budget:
- 12–18 low-poly meshes sharing 4 geometries and 2 materials
- `devicePixelRatio` capped at 2
- no post-processing
- rendering paused while the tab is hidden
- full disposal of GPU resources on teardown

### Amber and teal instead of red and green
Red/green colour blindness affects about 1 in 12 men, and a classic red-to-green signal can look nearly identical to them. Amber (`#F5A524`) and teal (`#2DD4BF`) differ strongly in both hue and lightness. Colour is never the only cue: the headline text changes in every state, and screen readers hear each change through a live region.

### Smaller details
- A round in progress is cancelled if you switch tabs, because hidden tabs slow down timers and frames, so the result would be wrong.
- The personal best is stored separately from the attempt history (capped at 100), so trimming old attempts never loses it.
- Corrupted or hand-edited `localStorage` data is cleaned up instead of crashing the page.

## Code structure

Everything lives in `index.html`, and the script is organised into clearly marked sections:

| Section | Responsibility |
|---|---|
| `game` | pure state machine: no DOM, no timers, no clock |
| `controller` | owns the waiting timer and the signal frame; browser APIs are injectable |
| `stats` | personal best, average of the last 5, verdicts |
| `storage` | defensive `localStorage` load, save and clear |
| `ui` | renders text and attributes, plus ARIA announcements |
| `scene` | Three.js background; a subscriber only |
| `main` | wiring: input → controller → UI → scene, and lazy 3D loading |

## Run locally

Download `index.html` and open it in a modern browser. That’s it.

You can also serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

An internet connection is needed for the Google Fonts and for Three.js, which loads from the jsDelivr CDN and is pinned to `three@0.170.0`. Offline, the game still works, with system fonts and the CSS background.

## Deploy to GitHub Pages

1. Push `index.html` to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then pick `main` and `/ (root)`, and save.
4. After a minute or two, the site is live at `https://<username>.github.io/<repository>/`.

## Tech stack

HTML · CSS (custom properties, `color-mix()`, `clamp()`) · vanilla JavaScript (ES module, import map) · [Three.js](https://threejs.org/) r170 · Google Fonts: Space Grotesk, Inter, JetBrains Mono

## Browser support

Current versions of Chrome, Edge, Firefox and Safari, on desktop and mobile. The 3D background needs WebGL 2; without it, the CSS background is used.

## Ideas for the future

- A small chart of your results over time
- A “session” mode: 5 attempts, then a summary with consistency (spread)
- A warning for results under 100 ms, which are usually anticipation rather than reaction
- Calibration for display and input latency
- Offline support as a PWA, with Three.js bundled locally
