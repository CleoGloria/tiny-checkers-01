[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/CleoGloria/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/CleoGloria/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 — checkers engine

A compact, deterministic 8x8 English draughts engine (OpenSpiel dialect)
in a single `main.py` (3,441 bytes, Python 3.13 stdlib only), built for
the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("Build the strongest checkers engine in 4 KB of Python").

## Design

- 64-bit bitboards; capture detection and quiet moves via big-int ops,
  multi-jump DFS only over candidate capturing pieces.
- Negamax alpha-beta with iterative deepening and a fixed node budget
  (deterministic node governor: 21M nodes per trial, 6k–22k per move —
  never a clock, no unseeded randomness).
- Fast-leaf move generation (no quiet-move enumeration at depth<=0),
  transposition table (packed ints, capped, deterministic clear), killer +
  history move ordering, capture extension, LMR on late quiet moves.
- Evaluation: man 100 / king 130, piece-square tables (house-style,
  advance + centre + back-rank), stronger trade term (//48) that pushes
  the engine to trade down and convert draws to wins when ahead.
  No randomness, no model calls.

## Practice results (local kit env, `grade-local` process driver)

J1 build (fast-leaf + ALLOW 21M nodes, stronger trade term //48):

| trial | Elo | W-D-L | think used |
|-------|-----|-------|------------|
| 0 | 1353 | 6-12-6 | 301 s |
| 1 | 1307 | 4-13-7 | 278 s |
| 2 | 1318 | 3-19-2 | 317 s |
| 3 | 1321 | 5-15-4 | 292 s |
| 4 | 1353 | 6-15-3 | 293 s |

Mean of the final packaged build: **1330** (previous G20 build: 1327).
House baseline (checkers-lite) is estimated at ~950–1,150 Elo, so the
engine clears it. Determinism: mock-env replay of a scripted 30-ply game
twice gave 30/30 identical moves. Max think per move ~1.1 s (limit 10 s);
0 refused moves; 0 time losses across all five J1 trials (360 s clock).

## Files

- `main.py` — the whole engine (kit-compressed source — makefun-compress/v1
  stub around an LZMA stream, unpacked at import; the readable source
  lives in the build log).
- `LICENSE` — MIT.
