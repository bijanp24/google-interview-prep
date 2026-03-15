# 8.8 Permutations with Dups

## Problem Statement

Write a method to compute all permutations of a string whose characters are not necessarily unique. The list of permutations should not have duplicates.

## Examples

- `"aab"` → `["aab", "aba", "baa"]`
- `"abc"` → `["abc", "acb", "bac", "bca", "cab", "cba"]` (same as no dups case)

## Constraints

- Characters in the input string may repeat.
- The output must contain no duplicate permutations.

## Complexity Targets

- **Time:** O(n!)
- **Space:** O(n!) for results

## Hints

<details>
<summary>Hint 1</summary>
If you use the approach from 8.7 directly, you'll get duplicates. How to avoid them?
</details>

<details>
<summary>Hint 2</summary>
Build a frequency map of characters. Pick characters from the map instead of the string.
</details>

<details>
<summary>Hint 3</summary>
At each position, try each *unique* character (decrement its count, recurse, restore count).
</details>

<details>
<summary>Hint 4</summary>
This naturally avoids duplicates because you never place the same character at the same position twice.
</details>
