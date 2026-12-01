# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/auh343342-bit/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/auh343342-bit/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

Deterministic 8x8 English Draughts engine in standard-library Python 3.13 (`main.py`, <= 4 KiB packed), built for the [make.fun 4 KB Python Checkers bounty](https://make.fun/bounty/tiny-checkers-01-run-20261201).

## Features
- 32-bit bitboard move generation for quiet steps, kings, and multi-jump captures.
- Iterative-deepening PVS with aspiration windows, transposition table, null-move pruning, reverse futility pruning, LMR, killers, and history heuristic.
- Tapered MG/EG evaluation with 16-bit lookup tables, runaway pawn detection, and king endgame chase.
- Deterministic node-budgeted time management across gauntlets.
