# 8.12 Eight Queens

## Problem Statement

Write an algorithm to print all ways of arranging eight queens on an 8x8 chess board so that none of them share the same row, column, or diagonal. In this case, "diagonal" means all diagonals, not just the two that bisect the board.

## Examples

- One valid solution: queens at (0,0), (1,4), (2,7), (3,5), (4,2), (5,6), (6,1), (7,3)
- **Total: 92 distinct solutions** for an 8x8 board

## Constraints

- 8x8 board.
- No two queens can be in the same row, column, or diagonal.
- Find **ALL** valid arrangements.

## Hints

<details>
<summary>Hint 1</summary>

Since each row must have exactly one queen, represent the solution as an array `columns[row] = col`.

</details>

<details>
<summary>Hint 2</summary>

Place queens row by row. For each row, try each column and check if it's valid.

</details>

<details>
<summary>Hint 3</summary>

To check validity: no same column, and no same diagonal. Diagonal check: `|row1 - row2| == |col1 - col2|`.

</details>

<details>
<summary>Hint 4</summary>

Backtrack: if no valid column exists for the current row, return and try the next column in the previous row.

</details>

## Complexity Targets

- **Time:** O(n!) where n = 8
- **Space:** O(n) for the board state
