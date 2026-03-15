# 8.2 Robot in a Grid

## Problem Statement

Imagine a robot sitting on the upper left corner of a grid with r rows and c columns. The robot can only move in two directions, right and down, but certain cells are "off limits" such that the robot cannot step on them. Design an algorithm to find a path for the robot from the top left to the bottom right.

## Examples

- 3x3 grid, no obstacles → path: `[(0,0), (0,1), (0,2), (1,2), (2,2)]` (one of many valid paths)
- 3x3 grid, cell (1,1) blocked → must go around the blocked cell

## Constraints

- The robot can only move right or down.
- Some cells are blocked/off-limits.
- Return one valid path, or indicate that no path exists.

## Complexity Targets

- **Time:** O(r * c)
- **Space:** O(r * c)

## Hints

<details>
<summary>Hint 1</summary>
Start from the end (bottom-right) and work backwards -- or start from the beginning.
</details>

<details>
<summary>Hint 2</summary>
From (r, c), the robot came from (r-1, c) or (r, c-1).
</details>

<details>
<summary>Hint 3</summary>
Use memoization to avoid revisiting cells that lead to dead ends.
</details>

<details>
<summary>Hint 4</summary>
Store failed points in a set. If (r, c) already failed, skip it immediately.
</details>
