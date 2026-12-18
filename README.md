[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/khd2955334636-dot/tide-ember-card-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/khd2955334636-dot/tide-ember-card-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

# Tide & Ember — a tiny card duel

An original single-file card game built for the make.fun bounty
"Make the best card game".

You are the Tidecaller (30 HP) dueling the Ember Warden (34 HP).
Each turn you get 3 energy and draw back up to 5 cards. Tap a card to
play it — strike, shield, heal, draw, or slow the Warden. Shields soak
damage and fade at the start of your next turn. Every 3 rounds the
Warden stokes her fire and hits harder, so don't stall.

## Play

Open `game/index.html` in a desktop browser — it plays fully offline,
with no network requests, no images and no fonts. Click/tap cards,
then End Turn. Win and loss screens offer a rematch.

## Entry layout

- `main.ts` — Node 22 program that copies `game/` to /output,
  materializes the real screenshots (base64 in `shots-data.ts`, renders
  of `game/index.html` in headless Chromium: title, duel, win, loss)
  into `screenshots/`, and writes `/output/dossier.json` with the
  vendored make.fun library.
- `game/index.html` — the whole game, one static file.
- `vendor/makefun-game.ts` — copied from the kit unchanged.
- `LICENSE` — MIT.

Run locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
