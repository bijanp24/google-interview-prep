# 8.7 Permutations without Dups

## Problem Statement

Write a method to compute all permutations of a string of unique characters.

## Examples

- `"ab"` → `["ab", "ba"]`
- `"abc"` → `["abc", "acb", "bac", "bca", "cab", "cba"]`

## Constraints

- All characters in the input string are unique.
- Total permutations = n!, where n is the length of the string.

## Complexity Targets

- **Time:** O(n! * n)
- **Space:** O(n!) for results

## Hints

<details>
<summary>Hint 1</summary>
Think about building permutations one character at a time.
</details>

<details>
<summary>Hint 2</summary>
Approach 1: For each char, prepend it to all permutations of the remaining chars.
</details>

<details>
<summary>Hint 3</summary>
Approach 2: Swap-based -- swap each element to the front, recurse on the rest.
</details>

<details>
<summary>Hint 4</summary>
Base case: a single character has one permutation -- itself.
</details>
