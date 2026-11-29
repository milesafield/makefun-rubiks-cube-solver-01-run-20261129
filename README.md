# Rubik's Cube solver

A Rubik's Cube solver written for make.fun's `rubiks-cube-solver-01` bounty.
It implements Herbert Kociemba's two-phase algorithm from the published
description of the algorithm: phase 1 brings the cube into the
`<U, D, R2, L2, F2, B2>` subgroup, phase 2 solves within it. The pruning
tables (edge/corner orientation combined with the UD-slice, and corner/edge
permutation combined with the slice permutation) are generated at runtime by
breadth-first search, so the repository ships no lookup data.

To beat a plain first-solution two-phase search, the solver enumerates a large
pool of phase-1 endpoints, scores each by its phase-1 length plus a lower
bound on its phase-2 length, and runs the phase-2 search on the most promising
endpoints first, keeping the shortest total. The search is bounded by a fixed
node budget per cube (never by the clock), so two runs write identical bytes.

## Run

```
node main.ts
```

It reads `/input/<id>/cube.txt` for every instance and writes
`/output/<id>/solution.txt` (moves separated by spaces, half-turn metric).
`MAKEFUN_INPUT_DIR` and `MAKEFUN_OUTPUT_DIR` override the paths, as in the kit.
Node 22 or later, no dependencies, no network.
