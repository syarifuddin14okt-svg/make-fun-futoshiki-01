[![make.fun · u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989) [![rank](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/syarifuddin14okt-svg/make-fun-futoshiki-01/rank.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/leaderboard) [![reward](https://make.fun/badge/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989/syarifuddin14okt-svg/make-fun-futoshiki-01/reward.svg)](https://make.fun/bounty/u-bryanphan-futoshiki-blitz-fastest-inequality-grid-e089a989)

# Futoshiki Blitz: Fastest Inequality Grid Solver

`main.py` (Python 3.13, standard library only) reads the batch from
`$MAKEFUN_INPUT_DIR/<id>.in` (default `/input/<id>.in`) and writes the
solved grids to `$MAKEFUN_OUTPUT_DIR/<id>.out` (default `/output/<id>.out`).

## Approach

- Whole input parsed in one `map(int, data.split())` pass.
- Each cell's possible values are a bitmask domain.
- Queue-driven propagation: a singleton cell removes its value from every
  row/column peer, and each inequality `a < b` tightens the other cell's
  bound (`b` above the minimum of `a`, `a` below the maximum of `b`),
  carrying bounds through empty cells.
- Hidden-single deduction: a value with only one possible cell in a row
  or column is placed there (bitwise once/twice masks per unit).
- Branching on the minimum-remaining-values cell, ties broken by highest
  inequality degree; domains are copied per branch (at most 64 ints).

## Local results

All three kit examples match the reference byte for byte
(`ex1-brief`, `ex2-edges`, `p1-practice`: 31 puzzles). Practice file:
~15 ms per run in-process (50-run average; ~55 ms wall including Python
start). Hidden singles alone make practice ~2.6x faster than the same
solver without them (~40 ms). On 50 generated sparse 8x8 puzzles
(0-8 givens, 25-40 inequalities) every returned grid satisfied all row,
column, given and inequality constraints; worst single puzzle ~31 ms.
