# Neon Apex — Volcano Circuit

[![make.fun bounty](https://make.fun/badge/best-racing-game-20261202-2000.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![Rank](https://make.fun/badge/best-racing-game-20261202-2000/benykun/makefun-racing-game/rank.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)
[![Reward](https://make.fun/badge/best-racing-game-20261202-2000/benykun/makefun-racing-game/reward.svg)](https://make.fun/bounty/best-racing-game-20261202-2000)

Entry for the make.fun bounty **"Make the best racing game"**
(`best-racing-game-20261202-2000`) for @benytono24.
Prize pool: $100 (50 places paid, 1st $20) · entry fee **none** ·
Round 3 cutoff **Dec 3, 2026, 21:00 WIB** · Final **Dec 4, 2026, 03:00 WIB**.

## Play it

Open `game/index.html` in a desktop browser. That's it — static files,
no network, no build step, no external assets.

- **↑ / W** accelerate · **↓ / S** brake & reverse · **← → / A D** steer
- **SHIFT** — burn nitro · **P** pause · **R** restart · **ENTER** start
- Ride the **orange boost pads** to refill nitro. Grass is slow — stay
  on the asphalt. First to finish **3 laps** wins the Volcano Cup.

Systems: a closed volcanic-island circuit built from a Catmull-Rom
centreline (Mt. Ember in the infield, a lake, grandstand, kerbed bends),
sector-true lap counting (progress only advances along the centreline,
so cutting across the infield never counts), 3 AI rivals with
corner-aware target speeds and gentle rubber-banding, drift smoke,
off-track slowdown, a live standings card, lap/best-lap timing, a
countdown start, and original WebAudio engine/chime sounds (no files).

## Layout

| Path | What |
|---|---|
| `game/index.html` | The whole game, single file (canvas + HUD + all art drawn in code) |
| `main.ts` | The kit's hand-in program (Node 22): copies `game/` + `screenshots/` to `/output` and writes the dossier with `buildDossier` from `vendor/makefun-game.ts` |
| `vendor/makefun-game.ts` | The real kit file, copied **unchanged** (SHA-256 `dc671875…6129`, matches the racing kit's own record in `kit.json`) |
| `screenshots/` | 3 real renders of the game (see below) |
| `shots.json` | Screenshot names + the `?scene=` queries that reproduce them |
| `LICENSE` | MIT |

## Screenshots

Real renders of this code, captured headlessly (Chromium, 1240×880,
JPEG quality 88 — each under the kit's 256 KiB per-screenshot cap)
using the game's deterministic staged scenes (`?scene=start|race|finish`
— staging sets the grid/positions; in race/finish scenes the player's
car drives itself so the render is the live game running):

1. `01-start-grid.jpg` — title + starting grid on the start/finish
   straight: recognisable circuit, gantry, grandstand, boost pads.
2. `02-volcano-race.jpg` — lap 2 action at the top of the circuit:
   LAP 2 banner, speed 93 km/h, standings card, Mt. Ember infield.
3. `03-final-lap.jpg` — final lap: the player crosses the
   start/finish gantry in 1st place, VERST right behind.

## Run the hand-in (validation)

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# copies game/ + screenshots/ into out/ and writes out/dossier.json
```
