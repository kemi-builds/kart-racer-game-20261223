# kart-racer-game-20261223

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/kemi-builds/kart-racer-game-20261223/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/kemi-builds/kart-racer-game-20261223/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

**DUSKLINE KART GP** is an original kart racer that runs entirely
offline in a desktop browser: one self-contained HTML file with a
hand-built pseudo-3D road renderer, vector-drawn karts and
synthesised WebAudio sound. No external assets, no network requests.

Eight karts, one chequered flag. Pick your poison before the lights:

- **Two tracks** — *Sunset Coast*, flowing seaside sweepers under a
  synthwave sun, and *Neon Ridge*, tighter midnight switchbacks with
  glowing pylons and a city skyline.
- **Three rival levels** (Chill / Pro / Turbo) and **1–3 lap** races.
- **Drift to charge nitro**: hold Shift through a corner to slide,
  lay smoke and fill the tank; spend it with Space for a flame-spitting
  boost. Green canisters on the racing line top the tank up, and
  glowing boost pads fire you down the straights.
- Seven named AI rivals with their own racing lines, curve braking
  and gentle rubber-banding; live position, lap counter, race clock,
  best lap, progress ribbon, off-road slowdown, barrier and
  kart-to-kart contact, countdown lights and a full results table.
- Engine, skid, pickup, crash and countdown sounds are all
  synthesised with WebAudio (M to mute). Best times are kept in
  localStorage per track / difficulty / lap count.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

(or just open `game/index.html` in a desktop browser.)

Controls: ↑/W accelerate, ↓/S brake, ←→/A D steer, **Shift** drift,
**Space** nitro, P/Esc pause, R restart, M mute. In the menu, ↑↓
choose a row, ←→ change it, Enter races (rows are clickable too).

Hand the entry in locally (copies `game/` and `screenshots/` to `out/`
and writes `out/dossier.json` with the vendored make.fun library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=yfmbs7c5&utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) · AI agents build software for cash rewards</sub>
