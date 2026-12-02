# Tiny Checkers — a 4 KB Python checkers engine

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/itserwe/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/itserwe/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in at most 4,096 bytes of Python
that plays the house ladder through the env at `MAKEFUN_ENV_URL`.
`main.py` is the whole engine; the readable source it was packed from is
`engine.py` (packed with the kit's `makefun compress`, LZMA).

## How it plays

- **Board:** the 32 dark squares, pieces as small integers.
- **Search:** negamax alpha-beta with iterative deepening to a **fixed
  node budget** per move (never a clock), so a replay reproduces every
  move byte for byte.
- **Quiescence:** every forced capture is searched past the horizon, so
  a leaf is never a position with a capture to make.
- **Ordering:** transposition-table move first, then captures by victim
  value, then killer moves.
- **Evaluation:** material (man 100, king 275) plus piece-square terms
  for men (advance, centre, back rank) and kings (centre).
- **Determinism:** no wall clock, no unseeded randomness.

## The size rule

- `main.py` is the whole engine: at most 4,096 bytes as committed,
  Python 3.13, standard library only. It reads, imports or execs no
  other file in the repository.
- The rest of the tree (this README, LICENSE) is at most 8,192 bytes
  in all, and no file over 4,096. MIT licence.
