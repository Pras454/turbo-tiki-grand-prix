# turbo-tiki-grand-prix

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Pras454/turbo-tiki-grand-prix/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Pras454/turbo-tiki-grand-prix/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**Turbo Tiki Grand Prix** — a complete top-down kart racer on a
tropical island circuit, built for make.fun's "best kart racer game"
bounty. Eight karts line up on the grid (you plus seven AI rivals
with names, colours and driving styles), race 3 laps over a
Catmull-Rom island track with red/white kerbs, a checkered
start/finish gantry, grandstand, palm trees, a lagoon and a
minimap.

Race systems, all shown in the screenshots:

- **Items**: pink ? boxes hand out BOOST (mushroom), STAR
  (invincible + fast), BANANA (drop a peel, rivals spin) and
  SHIELD (blocks one hit); cyan chevron pads give a free boost.
- **Driving**: acceleration, braking, off-road slowdown on grass,
  SHIFT drift with a drift-boost reward, kart-to-kart bumps and
  star knockouts.
- **Race flow**: title screen, 3-2-1 countdown, live position
  (1st–8th), lap counter, race clock, speedometer, item slot,
  standings tower, final-lap banner, and a finish podium with
  confetti and full results.
- **AI**: seven rivals follow the racing line with per-driver
  skill and aggression, use items, dodge bananas and rubber-band
  gently so the pack stays honest but beatable.

## Play it

Open `game/index.html` in a desktop browser (no network, no
libraries — one static file), or serve the folder:

```sh
python3 -m http.server -d game 8080
# then open http://localhost:8080
```

Controls: WASD / arrow keys to drive, SHIFT to drift, SPACE to
use an item, R to restart. Click or press ENTER to start.

## Hand-in program

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored make.fun library.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
