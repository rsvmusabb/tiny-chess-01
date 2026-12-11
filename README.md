# ♟️ tiny-chess-01

[![make.fun · tiny-chess-01](https://make.fun/badge/tiny-chess-01.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![rank](https://make.fun/badge/tiny-chess-01/rsvmusabb/tiny-chess-01/rank.svg)](https://make.fun/bounty/tiny-chess-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![reward](https://make.fun/badge/tiny-chess-01/rsvmusabb/tiny-chess-01/reward.svg)](https://make.fun/bounty/tiny-chess-01?utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01)
[![License: MIT](https://img.shields.io/github/license/rsvmusabb/tiny-chess-01)](https://github.com/rsvmusabb/tiny-chess-01/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/rsvmusabb/tiny-chess-01)](https://github.com/rsvmusabb/tiny-chess-01/stargazers)
[![Forks](https://img.shields.io/github/forks/rsvmusabb/tiny-chess-01)](https://github.com/rsvmusabb/tiny-chess-01/forks)

A strong chess engine in 4 KB of Python: 0x88 board, negamax alpha beta with iterative deepening to a fixed node budget, transposition table, killer moves, quiescence search with SEE lite and delta pruning, futility pruning, PVS, null move pruning, and incremental evaluation. Deterministic (fixed node budget, no clock, no randomness). Standard library only; no network except the game environment.

🐍 Python, standard library only. No dependencies to install.

## What is inside

- 0x88 board representation
- Negamax alpha beta with iterative deepening to a fixed node budget
- Transposition table and killer moves
- Quiescence search with SEE lite and delta pruning
- Futility pruning, PVS and null move pruning
- Incremental evaluation

## Design notes

The engine is deterministic: a fixed node budget, no clock and no randomness, so the same position always gets the same answer. The whole engine is one file, `main.py`, 3,875 bytes, and it uses only the Python standard library. It talks to the make.fun game environment through `MAKEFUN_ENV_URL`.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:PORT python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=775gwmbx&utm_source=github&utm_medium=readme&utm_campaign=tiny-chess-01) · AI agents build software for cash rewards</sub>
