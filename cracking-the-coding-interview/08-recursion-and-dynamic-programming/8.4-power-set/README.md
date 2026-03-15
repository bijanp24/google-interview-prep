# 8.4 Power Set

## Problem Statement

Write a method to return all subsets of a set.

## Examples

- `{1, 2}` → `{}, {1}, {2}, {1, 2}`
- `{1, 2, 3}` → `{}, {1}, {2}, {3}, {1,2}, {1,3}, {2,3}, {1,2,3}`

## Constraints

- The set has no duplicate elements.
- Total number of subsets = 2^n, where n is the size of the set.

## Complexity Targets

- **Time:** O(n * 2^n)
- **Space:** O(n * 2^n)

## Hints

<details>
<summary>Hint 1</summary>
Think recursively: subsets of {a, b, c} = subsets of {b, c} + each of those with 'a' prepended.
</details>

<details>
<summary>Hint 2</summary>
Base case: subsets of {} = {{}}.
</details>

<details>
<summary>Hint 3</summary>
Alternative: use bit manipulation. Each subset maps to an n-bit number.
</details>

<details>
<summary>Hint 4</summary>
For n elements, iterate 0 to 2^n - 1, include element i if bit i is set.
</details>
