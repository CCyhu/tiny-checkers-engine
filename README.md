# Tiny Checkers Engine

Deterministic 8x8 English-draughts engine in <= 4,096 bytes of Python 3.13 (stdlib only).

## Architecture
- **Representation**: 32-bit bitboards (`bp`, `wp`, `kp`), packed 16-bit half-board evaluation lookup tables (`2x65,536`), bit-reversed back-rank guard table, exact capture DFS, and cross-checked legal-move mapping.
- **Search**: Iterative-deepening negamax PVS with fixed deterministic node budget (zero clock reads, zero RNG), 2-phase TT-before-movegen, capture quiescence, single-reply extensions, LMR, killer/history with malus, and instant lone-move play.
- **Evaluation & Conversion**: Material + endgame trade-down, advancement, back-rank/bridge guard, support, flank balance, mobility, runaway cones, system-of-the-move opposition + tempo, endgame mop-up (king proximity, enemy king restriction, double-corner avoidance), contempt/draw-avoidance when ahead or equal, and odds-adaptive draw-seeking when down material.
- **License**: MIT (see `LICENSE`).
