# 8.10 Paint Fill

## Problem Statement

Implement the "paint fill" function that one might see on many image editing programs. That is, given a **screen** (represented by a two-dimensional array of colors), a **point**, and a **new color**, fill in the surrounding area until the color changes from the original color.

## Examples

Given a 5x5 grid:

```
Before (color 0 = '.', color 1 = '#'):

. . . . .
. # # . .
. # # . .
. . . . .
. . . . .

Paint fill at (1,1) with color 2 ('*'):

. . . . .
. * * . .
. * * . .
. . . . .
. . . . .
```

All four connected cells of color 1 become color 2. The surrounding color-0 cells are unchanged.

## Constraints

- Screen is a 2D array of integer color values
- Use **4-directional connectivity** (up, down, left, right) -- not diagonal
- If the new color is the same as the original color, no work is needed

## Complexity Targets

- **Time:** O(n) where n = total number of pixels in the screen
- **Space:** O(n) for recursion stack in worst case

---

## Hints

<details>
<summary>Hint 1</summary>

This is essentially a flood fill problem. Think BFS or DFS starting from the given point.

</details>

<details>
<summary>Hint 2</summary>

Start at the given point. If it matches the original color, change it to the new color and recurse on its four neighbors (up, down, left, right).

</details>

<details>
<summary>Hint 3</summary>

What's your base case? Return when: the point is out of bounds, the cell has already been visited/changed, or the cell's color doesn't match the original color.

</details>

<details>
<summary>Hint 4</summary>

Be careful not to infinite-loop. The color change itself serves as the "visited" marker -- once you change a cell's color, it no longer matches the original color, so recursion won't revisit it. But make sure you handle the edge case where new color equals original color.

</details>
