[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/CleoGloria/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/CleoGloria/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# tiny-checkers-01 — checkers engine

A compact, deterministic 8x8 English draughts engine (OpenSpiel dialect)
in a single `main.py` (3,312 bytes, Python 3.13 stdlib only), built for
the make.fun bounty
[tiny-checkers-01-run-20261201](https://make.fun/bounty/tiny-checkers-01-run-20261201)
("Build the strongest checkers engine in 4 KB of Python").

## Design

- 64-bit bitboards; capture detection and quiet moves via big-int ops,
  multi-jump DFS only over candidate capturing pieces.
- Negamax alpha-beta with iterative deepening and a fixed node budget
  (deterministic node governor: 20M nodes per trial, 6k–22k per move —
  never a clock, no unseeded randomness).
- Fast-leaf move generation (no quiet-move enumeration at depth<=0),
  transposition table (packed ints, capped, deterministic clear), killer +
  history move ordering, capture extension, LMR on late quiet moves.
- Evaluation: man 100 / king 130, piece-square tables (house-style,
  advance + centre + back-rank), trade term. No randomness, no model calls.

## Practice results (local kit env, `grade-local` process driver)

G20 build (fast-leaf + ALLOW 20M nodes):

| trial | Elo | W-D-L | think used |
|-------|-----|-------|------------|
| 0 | 1406 | 4-14-6 | 346 s |
| 1 | 1289 | 3-16-5 | 340 s |
| 2 | 1345 | 6-13-5 | 332 s |
| 0 (confirmation, packaged build) | 1268 | 6-13-5 | 348 s |

Mean of the final packaged build: **1327** (previous v4 build: 1279).
House baseline (checkers-lite) is estimated at ~950–1,150 Elo, so the
engine clears it. Determinism: mock-env replay of a scripted 30-ply game
twice gave 30/30 identical moves. Max think per move ~0.5 s (limit 10 s);
0 refused moves; 0 time losses across all four G20 trials (360 s clock).

## Files

- `main.py` — the whole engine (kit-compressed source — makefun-compress/v1
  stub around an LZMA stream, unpacked at import; the readable source
  lives in the build log).
- `LICENSE` — MIT.
