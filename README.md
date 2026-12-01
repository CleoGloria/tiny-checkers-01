# tiny-checkers-01 — checkers engine

A compact, deterministic 8x8 English draughts engine (OpenSpiel dialect)
in a single `main.py` (4,078 bytes, Python 3.13 stdlib only).

## Design

- 64-bit bitboards; capture detection and quiet moves via big-int ops,
  multi-jump DFS only over candidate capturing pieces.
- Negamax alpha-beta with iterative deepening and a fixed node budget
  (deterministic node governor: 18M nodes per trial, 6k–22k per move —
  never a clock, no unseeded randomness).
- Transposition table (capped, deterministic clear), killer + history
  move ordering, capture extension, LMR on late quiet moves.
- Evaluation: man 100 / king 130, piece-square tables (house-style,
  advance + centre + back-rank), trade term. No randomness, no model calls.

## Practice results (local kit env, `grade-local` process driver)

| trial | Elo | W-D-L | think used |
|-------|-----|-------|------------|
| 0 | 1341 | 7-12-5 | 278 s |
| 1 | 1232 | 6-10-8 | 289 s |
| 2 | 1265 | 4-12-8 | 279 s |

Mean of the final packaged build: **1279**. House baseline
(checkers-lite) is estimated at ~950–1,150 Elo, so the engine clears it,
but the margin is thinner than the 1,385 target — see BUILD.md for
the improvement notes (TT policy, king value, node budget). Determinism:
mock-env replay of a scripted 30-ply game twice gave 30/30 identical
moves. Max think per move ~0.5 s (limit 10 s); 0 refused moves.

## Files

- `main.py` — the whole engine (LZMA + base85 packed source, unpacked at
  import; the readable source lives in the build log).
- `LICENSE` — MIT.
