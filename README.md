# ECHO

A browser-based time-loop puzzle game built for **Syntax Hacks 2026**.

Every run is recorded tick by tick. When a loop ends—either because time runs out, you press **Space**, or you hit a hazard—your previous run becomes an **Echo** that replays your exact path alongside you. Cooperate with your past selves to hold switches, drop laser barriers, absorb turret fire, and escape all 6 rooms.

## Features
- **Fixed-timestep replay engine (60 Hz):** Deterministic movement recording and simultaneous multi-Echo playback.
- **Interactive mechanics:** Linked pressure switches, sliding gates, laser barriers, and turrets whose bolts can be body-blocked by Echoes.
- **6 handcrafted rooms:** `First Echo`, `Dual Lock`, `Relay`, `Human Shield`, `The Vault`, and `Paradox` with Par loop targets and star ratings.
- **Procedural audio:** Synthesized Web Audio API sound effects with a mute toggle (no external audio assets).
- **Zero dependencies & instant play:** Pure HTML5 Canvas, CSS, and vanilla JavaScript. No API keys, build steps, or backend required.
- **Responsive controls:** Keyboard input plus on-screen touch D-pad for mobile play.

## Controls
- **Move:** `WASD` or Arrow keys (on-screen D-pad on touch devices)
- **End Loop / Spawn Echo:** `Space` or `E`
- **Reset Level (clear Echoes):** `R`
- **Mute / Unmute SFX:** `M`

## Run Locally
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (or serve it with any static file server):
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Deploy
Drop `index.html` onto **GitHub Pages**, **Cloudflare Pages**, **Vercel**, or **Netlify**—no build command needed.

## Disclosures
Built during Syntax Hacks 2026 with zero external libraries or third-party assets. All rendering and sound effects are implemented natively using HTML5 Canvas and the Web Audio API. AI assistance (Gemini) was used during development for brainstorming, code generation, and copy editing.
