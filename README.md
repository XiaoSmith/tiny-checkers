# Tiny Checkers — 4KB Python Engine

A 4KB Python checkers engine for the make.fun competition. 32-bit bitboards, Zobrist transposition table, negamax with alpha-beta pruning, PVS and capture quiescence. It plays the full game through the make.fun environment protocol.

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/XiaoSmith/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/XiaoSmith/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

## How it plays

- `main.py` (3,947 bytes) is the whole engine: Python 3.13, standard library only.
- Persistent-process HTTP protocol: `POST /game {}`, `POST /move {"game": n, "move": "c3d4"}`, `POST /resign`.
- Fixed node budgets, never the clock: deterministic, replayable.

## License

MIT — see `LICENSE`.
