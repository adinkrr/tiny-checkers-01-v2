# tiny-checkers-01-v2

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/adinkrr/tiny-checkers-01-v2/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/adinkrr/tiny-checkers-01-v2/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB checkers engine (8x8 English draughts) in pure Python 3.13 stdlib:
bitboard move generator, PVS + transposition table + killers/history, LMR,
single-reply extension, capture quiescence, and a tuned material+positional
evaluation. 100% deterministic — search is bounded by a fixed node budget,
never by wall-clock time. Local Elo ~1085 (5 clean ladder trials, 120 games).
Built for the make.fun `tiny-checkers-01` bounty.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=j3a6r6fg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
