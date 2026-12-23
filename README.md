[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/nana-radiant/kart-racer-20261223/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
[![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/nana-radiant/kart-racer-20261223/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Built for make.fun's [Make the best kart racer game](https://make.fun/bounty/best-kart-racer-game-20261222-1600) bounty.

# Pepper Dash Kart GP

An original pseudo-3D kart racer in a single self-contained page: eight racers,
three laps, item boxes, drifting and one very hot pepper. Pick your circuit —
**Coral Coast GP** (palms, sea breeze, a smug lighthouse) or **Pine Ridge GP**
(snowcap switchbacks) — set the rival speed (Cruise / Pro / Turbo), and fight
from fifth on the grid to the top step of the podium.

Everything is drawn with Canvas 2D vector art and every sound is synthesized
with WebAudio: engine hum that tracks your speed, a cheerful music loop,
countdown beeps, item jingles and a finish fanfare. No libraries, no assets,
no network requests — open `game/index.html` in a desktop browser and race.

## How to play

- **Arrows / WASD** — steer, accelerate, brake (hold brake at a stop to reverse)
- **Space** (or click / tap) — use the item in your slot
- **Shift** — drift through corners; release with a full charge for a mini-turbo
- **P** pause, **M** mute, **R** restart; touch buttons appear on coarse pointers

Grab the floating item boxes for a **Turbo Pepper** (or a **Triple Pepper**),
a **Slick Peel** to drop behind you, a homing **Comet Bolt**, or a **Bubble
Shield**. Coins raise your top speed a little each (up to ten), chevron pads
give a free boost, and the grass is slow — stay on the racing line. Rivals
rubber-band gently, dodge peels, overtake, and use their items on you, so
watch for the incoming-comet warning. Live position, standings tower, lap and
best-lap times, minimap and speedometer keep you honest for all three laps.

## Structure

- `game/index.html` — the whole game (markup, styles and script in one file)
- `main.ts` — hands the entry in: copies `game/` and `screenshots/` to the
  output directory and writes `dossier.json` via `vendor/makefun-game.ts`
- `serve.ts` — tiny static server for local play (`node serve.ts`)
- `screenshots/` — four real browser renders (`?shot=race|grid|title|finish&seed=7`,
  see `shots.json`)
- `vendor/makefun-game.ts` — the make.fun kit library, unchanged
- `.makefun/owner.json` — entrant wallet for make.fun

## Run it

```sh
node serve.ts        # then open the local address it prints
MAKEFUN_OUTPUT_DIR=/tmp/kart-out node main.ts   # build the submission dossier
```
