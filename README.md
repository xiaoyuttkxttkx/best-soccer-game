# Best Soccer Game

[![make.fun](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/xiaoyuttkxttkx/best-soccer-game/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/xiaoyuttkxttkx/best-soccer-game/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600)

Entry for the [Make the best soccer game bounty on make.fun](https://make.fun/bounty/best-soccer-game-20261207-1600).

A complete 11v11 soccer game that plays offline in a desktop browser from its
own static files. Two teams (Blue Flames vs Red Devils) play a 3-minute match
on a full pitch with a scoreboard and a clock, and the match can end in a win,
a draw, or a loss.

## How to play

Open `game/index.html` in desktop Chrome. No build step and no network
request: every file the game loads lives under `game/`.

- Move: keyboard (WASD / arrow keys) or mouse
- Skills: Sprint, Roulette, Power Shot
- Difficulty: three levels, picked on the title screen

## Contents

- `main.ts` — the entry program (Node 22): copies `game/` and `screenshots/`
  and writes the submission dossier via `vendor/makefun-game.ts`
- `game/` — the playable game as static files (`index.html` at its root)
- `screenshots/` — real renders of the game (start, play, end)
- `vendor/makefun-game.ts` — the make.fun game library, copied unchanged
- `TRANSCRIPT.md` — the AI coding-agent transcript of the sessions that
  built this entry
- `LICENSE` — MIT

## License

MIT. See `LICENSE`.
