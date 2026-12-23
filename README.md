# 🍵 Tea Terrace Grand Prix

[![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/SteveLin190/makefun-kart-racer/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/SteveLin190/makefun-kart-racer/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600)

An original kart racer for the make.fun bounty “Make the best kart racer game”,
set on a winding circuit through terraced tea gardens.

Eight karts line up on the starting grid — you against Mint, Ginger, Jujube,
Licorice, Chrys, Osman and Pepper. Race **3 laps**, grab item boxes, and cross
the chequered finish line first.

## How it plays

- **Track** — a closed Catmull-Rom circuit with red/white kerbs, off-road
  slowdown on the grass, a painted starting grid, a chequered start/finish
  line under a Tea Terrace GP gantry, and a live minimap.
- **Items** — item boxes respawn around the circuit and deal position-weighted
  items: ⚡ Ginseng Boost, 🌶 Chili-Oil Slick (drop it behind you; rivals spin
  out), 🫖 Teapot-Lid Shield (blocks one slick). AI rivals pick up and use
  items too.
- **Race** — countdown start, lap counter with best-lap time, live position
  (1st–8th) and standings, gentle rubber-banding, kart-to-kart bumps, spin-outs,
  a finish you can cross first, and a full results screen with restart.
- **Controls** — ↑↓←→ or WASD to drive, Space or click to use the item, R to
  restart. Synthesised sound effects, no audio files.

## Play locally

```sh
node serve.ts   # then open http://localhost:8080
```

The game is plain static files under `game/` — no build step, no network
request, desktop keyboard and mouse friendly.

## Hand-in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` copies `game/` and `screenshots/` to the output directory and
writes `dossier.json` with the vendored make.fun library.
