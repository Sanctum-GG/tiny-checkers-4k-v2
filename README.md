# tiny-checkers-4k-v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Sanctum-GG/tiny-checkers-4k-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Sanctum-GG/tiny-checkers-4k-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers (English draughts) engine in at most 4,096 bytes of Python: alpha-beta search with iterative deepening to a fixed node budget, transposition table, killer + history move ordering, quiescence on forced captures, and a material + piece-square evaluation. Deterministic: fixed node budget, no clock, no randomness. It talks to the trial env over HTTP only and makes no model calls.

The source is shipped as a zlib-compressed payload (explicitly allowed by the competition rules); the unpacker is the two lines at the top of `main.py`. Eval piece-square terms follow the shape of the house engine's published tables in the competition kit (MIT). Trial-2 Elo 1210 (BASE 10000).

## Run it

```sh
python3 main.py
```

The engine plays through the trial env at `MAKEFUN_ENV_URL` (served per trial by the competition harness).

---

Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards
