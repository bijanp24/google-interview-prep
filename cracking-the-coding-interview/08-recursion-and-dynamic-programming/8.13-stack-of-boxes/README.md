# 8.13 Stack of Boxes

## Problem Statement

You have a stack of n boxes, with widths w_i, heights h_i, and depths d_i. The boxes cannot be rotated and can only be stacked on top of one another if each box in the stack is strictly larger than the box above it in width, height, and depth. Implement a method to compute the height of the tallest possible stack. The height of a stack is the sum of the heights of each box.

## Examples

- Boxes: `[(1,1,1), (2,2,2), (3,3,3)]` -> tallest = **6** (all three stacked: 1+2+3)
- Boxes: `[(1,1,1), (2,2,2), (1,3,3)]` -> tallest = **3** (stack (1,1,1) on (2,2,2); cannot use (1,3,3) with (2,2,2) since width 1 is not > 2; (1,1,1) is not strictly smaller than (1,3,3) in all dims since width 1 = 1)
- Boxes: `[(3,4,1), (2,6,2), (1,2,3)]` -> tallest = **6** (only single boxes stack; none is strictly larger in all dims than another; max single height is 6)

## Constraints

- Strictly larger means `w_i > w_j` AND `h_i > h_j` AND `d_i > d_j`.
- Boxes cannot be rotated.
- Each box is represented as `(w, h, d)` -- width, height, depth.

## Hints

<details>
<summary>Hint 1</summary>

Sort boxes by one dimension (e.g., height descending). This doesn't solve it but reduces the search space.

</details>

<details>
<summary>Hint 2</summary>

For each box, compute the tallest stack with that box on the bottom. The answer is the max over all boxes.

</details>

<details>
<summary>Hint 3</summary>

`tallestStack(i) = h_i + max(tallestStack(j))` for all j where box j can sit on box i.

</details>

<details>
<summary>Hint 4</summary>

Memoize `tallestStack(i)`. This is similar to the Longest Increasing Subsequence problem.

</details>

## Complexity Targets

- **Time:** O(n^2)
- **Space:** O(n)
