# 8.14 Boolean Evaluation

## Problem Statement

Given a boolean expression consisting of the symbols `0` (false), `1` (true), `&` (AND), `|` (OR), and `^` (XOR), and a desired boolean result value `result`, implement a function to count the number of ways of parenthesizing the expression such that it evaluates to `result`.

## Examples

- `countEval("1^0|0|1", False)` -> **2**: `"1^((0|0)|1)"` and `"1^(0|(0|1))"`
- `countEval("0&0&0&1^1|0", True)` -> **10**

## Constraints

- Expression alternates between symbols (`0`/`1`) and operators (`&`/`|`/`^`).
- Expression is valid.
- Result is boolean (`True`/`False`).

## Hints

<details>
<summary>Hint 1</summary>

Try each operator as the "root" -- split the expression there into left and right subexpressions.

</details>

<details>
<summary>Hint 2</summary>

For each split point, count how many ways left=True, left=False, right=True, right=False.

</details>

<details>
<summary>Hint 3</summary>

Based on the operator, compute how many combinations give the desired result. For example, for AND to be True, both sides must be True. For OR to be True, at least one side must be True.

</details>

<details>
<summary>Hint 4</summary>

Memoize on `(left_index, right_index, result)` to avoid recomputation. This is interval DP.

</details>

<details>
<summary>Hint 5</summary>

Total ways for a subexpression = countTrue + countFalse. Use this to derive countFalse from countTrue or vice versa.

</details>

## Complexity Targets

- **Time:** O(n^3) where n = length of expression
- **Space:** O(n^2)
