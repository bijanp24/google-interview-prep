# 8.9 Parens

## Problem Statement

Implement an algorithm to print all valid (properly opened and closed) combinations of n pairs of parentheses.

## Examples

- `n=1` → `["()"]`
- `n=2` → `["(())", "()()"]`
- `n=3` → `["((()))", "(()())", "(())()", "()(())", "()()()"]`

## Constraints

- n >= 0.
- The output count follows the Catalan numbers.

## Complexity Targets

- **Time:** O(4^n / sqrt(n)) -- Catalan number
- **Space:** O(n) for recursion stack

## Hints

<details>
<summary>Hint 1</summary>
Build the string character by character. At each position, you can add '(' or ')'.
</details>

<details>
<summary>Hint 2</summary>
You can add '(' if you haven't used all n opening parens yet.
</details>

<details>
<summary>Hint 3</summary>
You can add ')' if the number of ')' so far is less than the number of '(' so far.
</details>

<details>
<summary>Hint 4</summary>
Track open_count and close_count. Recurse with constraints: open < n, close < open.
</details>
