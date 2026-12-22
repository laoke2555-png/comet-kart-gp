# Comet Kart GP — Neon Harbor Cup

An original pseudo-3D kart racer in a single HTML file. Eight karts race
three laps around a lantern-lit harbor circuit at dusk: drift through the
corners to charge a boost, grab **? boxes** for Rocket Fizz, Bubble Shields,
Oil Slicks and the Comet Star, hit the teal boost pads, and cross the line
first for the podium.

![Mid-race: drifting in 4th with a Rocket Fizz in hand](screenshots/1-race.jpg)

## How to play

Open `game/index.html` in desktop Chrome (no server, no network requests —
everything, including the procedural engine sound, is in the one file).

| Input | Action |
|---|---|
| ↑ / W | Accelerate |
| ↓ / S | Brake |
| ← → / A D | Steer |
| Hold **Shift** (or Space) while steering | Drift — release to fire the drift boost |
| **E** / X, or click | Use the item in your slot |
| **C** | Toggle mouse steering (hold mouse, move to steer) |
| **P** | Pause |
| **R** | Restart the cup |
| **M** | Mute |

You start 8th on the grid. The HUD shows live standings, lap and race time,
best/last lap, a circuit minimap with every kart plotted, your position, the
item slot, a speedometer and the drift-charge meter. Items are weighted by
position: leaders mostly draw defensive slicks and shields, while the back
of the pack can pull the Comet Star — five seconds of invincible speed that
spins out anyone you touch. Oil slicks spin out the unwary (a Bubble Shield
eats one hit), running off the tarmac scrubs your speed, and the seven rival
drivers — Pippa, Marlo, Juniper, Otto, Sable, Bruno and Wren — use their own
items, dodge slicks and fight for the racing line. Your best cup time is
kept between visits.

## Screenshots

1. `screenshots/1-race.jpg` — lap 2, drift boost firing, item boxes ahead.
2. `screenshots/2-grid.jpg` — the starting grid under the gantry, countdown.
3. `screenshots/3-final-lap.jpg` — final lap, chasing Pippa.
4. `screenshots/4-podium.jpg` — the Neon Harbor podium and full results.

Staged views are reproducible with `game/index.html?shot=race|grid|final|podium&seed=7`.

## Tech

- `game/index.html` — the whole game: segmented pseudo-3D road renderer,
  vector-drawn karts/lanterns/billboards (no image assets), item/drift/boost
  systems, rubber-banded AI, minimap, procedural WebAudio (engine, jingles).
- `main.ts` — Node 22 hand-in program; copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` via `vendor/makefun-game.ts`.
- No dependencies, no build step, no network requests.

## License

MIT — see `LICENSE`.
