# Tiny Checkers Engine

Deterministic 8x8 English Draughts engine in standard-library Python 3.13 (`main.py`, <= 4 KiB packed).

## Features
- 32-bit bitboard move generation for quiet steps, kings, and multi-jump captures.
- Iterative-deepening Principal Variation Search with aspiration windows, transposition table, null-move pruning, reverse futility pruning, late move reductions, killer moves, and history heuristic.
- Tapered middlegame/endgame evaluation using 16-bit lookup tables, runaway pawn detection, and king endgame chase heuristics.
- Deterministic node-budgeted time management across gauntlets.
