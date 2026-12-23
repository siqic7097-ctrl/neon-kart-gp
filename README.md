# Neon Kart GP

A polished, single-file, top-down kart racer that runs entirely in the browser.
No downloads, no build step, no external assets — just open `game/index.html` and race.

You start 4th on the grid against three AI rivals (Vega, Juno and Milo) over
**3 laps** of a winding circuit. Drift through corners to charge a mini-turbo,
grab item boxes for boosts, shields and bananas, keep off the grass, and hunt
down the win.

## How to play

1. Open `game/index.html` in any modern browser (desktop or mobile), or run `node serve.ts` and visit `http://localhost:8080`.
2. Click **START RACE** (or press `Enter` / `Space`).
3. Wait for the 3‑2‑1‑GO countdown, then race 3 laps.
4. Your live position, lap, race time, best/last lap, speed, held item and
   drift charge are shown in the HUD; the minimap (top-right) tracks everyone.
5. Cross the finish line to see the full results table, then hit
   **RACE AGAIN** (or press `R`) for a rematch.

### Tips

- **Drift early, release late.** Hold drift while steering through a corner;
  the drift bar fills cyan → violet → pink. Release after ~0.55 s for a
  mini-turbo, or after ~1.35 s for a super mini-turbo.
- **Grass is slow.** Leaving the asphalt caps your speed hard — the curbs are
  your friend, the lawn is not.
- **Items:** item boxes respawn every 6 seconds. Trailing racers have better
  luck. A shield blocks one banana; a banana spins out whoever hits it
  (including you, if you loop back over your own after a couple of seconds).
- The AI rivals rubber-band *mildly*, so a clean, drift-heavy race always wins.

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Accelerate | `↑` or `W` | GAS button |
| Brake / reverse | `↓` or `S` | BRAKE button |
| Steer | `←` `→` or `A` `D` | ◀ ▶ buttons |
| Drift (release = boost) | `Shift` | DRIFT button |
| Use item | `Space` or `E` | ITEM button |
| Pause / resume | `P` or `Esc` | — |
| Restart race | `R` | — |
| Mute / unmute | `M` or the speaker button | speaker button |
| Start race | `Enter` or `Space` | START RACE button |

## Features

- **Complete race flow** — animated title screen with an aerial track tour,
  3‑2‑1‑GO countdown, 3-lap race, live position ranking (1st–4th), lap timing
  with best/last lap, finish/results screen, instant restart and pause
  (auto-pauses when the tab loses focus).
- **Arcade kart physics** — acceleration, braking and reverse, speed-sensitive
  steering, drift with chargeable mini-turbo release boost, off-track grass
  slowdown, kart-to-kart collision with camera shake, wrong-way and off-track
  warnings.
- **3 AI opponents** — follow the racing line with per-driver skill and line
  variation, brake for curvature, overtake/dodge nearby karts, drift in tight
  corners, pick up and use items, and rubber-band mildly to keep races close
  but fair.
- **Items** — boost, shield and banana pickups from respawning item boxes,
  usable by both the player and the AI.
- **Track & visuals** — closed Catmull-Rom spline circuit rendered on canvas:
  mowed-stripe grass, red/white curbs, asphalt with edge lines and a dashed
  centre line, checkered start strip, trees, tire stacks, kart shadows,
  skid marks, drift smoke, grass dust, boost flames and pickup bursts.
- **Minimap** — live circuit map with colour-coded kart dots.
- **Sound** — fully synthesized WebAudio: engine that tracks your speed,
  countdown beeps, pickup/boost/shield/spin/lap/finish jingles. Starts on the
  first user gesture (browser autoplay rules) and is mutable with `M`.
- **Responsive** — canvas resizes to any window, camera zoom adapts to screen
  size, high-DPI aware, and touch controls appear automatically on mobile.

## Tech

- One self-contained `index.html`: HTML + CSS + vanilla JavaScript.
- Canvas 2D rendering with pre-built `Path2D` track geometry; a fixed
  spline-sample model (520 samples/lap) drives progress, lap counting,
  off-track detection and the AI racing line.
- WebAudio oscillators for all sound — zero audio files.
- No external CDNs, fonts, images or libraries; all artwork is drawn in code
  and the game, name and characters are original.

## Run instructions

- **Simplest:** double-click `game/index.html`, or drag it into a browser window.
- **Local server (optional):** from this folder run `node serve.ts`
  and visit `http://localhost:8080`.
- **make.fun entry build:** `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
  copies `game/` and `screenshots/` to `out/` and writes `out/dossier.json`.
- Works offline once the file is on your device. Best experienced with sound on.
