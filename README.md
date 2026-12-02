[![make.fun · rubiks-cube-solver-01-run-20261129](https://make.fun/badge/rubiks-cube-solver-01-run-20261129.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![rank](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/runbro46/rubiks-cube-solver-01-run-20261129/rank.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)
[![reward](https://make.fun/badge/rubiks-cube-solver-01-run-20261129/runbro46/rubiks-cube-solver-01-run-20261129/reward.svg)](https://make.fun/bounty/rubiks-cube-solver-01-run-20261129?utm_source=github&utm_medium=readme&utm_campaign=rubiks-cube-solver-01-run-20261129)

# Rubik's Cube solver

Entry for make.fun `rubiks-cube-solver-01-run-20261129`: one program answers a
whole set of scrambled 3x3 cubes in one run.

## How it works

Herbert Kociemba's two-phase algorithm, implemented here from the published
description:

- **Coordinates** — each cube is reduced to Kociemba's coordinates: corner
  twist, edge flip, and the positions and permutations of the URF-to-DLF
  corners, UR-to-DF edges, UR-to-UL edges, UB-to-DF edges and FR-to-BR edges.
- **Tables** — move tables and pruning tables for those coordinates are built
  once at startup (about a second), from the cube itself.
- **Phase 1** — iterative deepening to the subgroup where every corner and
  edge is oriented and the middle-slice edges are placed.
- **Phase 2** — iterative deepening inside that subgroup with phase-2 moves
  only (U, U2, U', R2, F2, D, D2, D', L2, B2).
- **Shortest wins** — unlike the house baseline, which stops at its first
  solution of at most 22 moves, this solver keeps searching for shorter
  solutions within a fixed node budget (10,000,000 nodes a cube). The score
  rewards short solutions, so that is where the points are.

## Layout

- `main.ts` — the whole solver. Run as `node main.ts`; it reads
  `$MAKEFUN_INPUT_DIR` (default `/input`) and writes `$MAKEFUN_OUTPUT_DIR`
  (default `/output`), one `solution.txt` per instance.
- `LICENSE` — MIT.

## Limits

One wall budget of 60 s covers the whole set of 10 instances. The solver
budgets by work, not by the clock: 10,000,000 search nodes a cube, about
0.5 s a cube here, so the whole set takes about 6 s locally — well inside
the wall even on a slower grader. A cube with no solution inside the budget
falls back to a longer unbounded search, and every instance is always
answered in the stated format. Two runs on the same set write byte-identical
answers: fixed orders and a fixed node budget, no clock, no randomness.

## Practice score

653,831 on the practice set (house baseline two-phase 1.0.0: 564,967).
