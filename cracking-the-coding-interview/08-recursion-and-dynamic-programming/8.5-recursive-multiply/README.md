# 8.5 Recursive Multiply

## Problem Statement

Write a recursive function to multiply two positive integers without using the `*` operator (or `/` operator). You can use addition, subtraction, and bit shifting, but you should minimize the number of those operations.

## Examples

- `multiply(5, 3)` → `15`
- `multiply(8, 7)` → `56`
- `multiply(0, 5)` → `0`

## Constraints

- Both inputs are positive integers.
- Minimize the total number of operations (additions, subtractions, bit shifts).

## Complexity Targets

- **Time:** O(log(min(a, b)))
- **Space:** O(log(min(a, b)))

## Hints

<details>
<summary>Hint 1</summary>
8 x 7 = 8 + 8 + 8 + 8 + 8 + 8 + 8. But that's O(n) additions.
</details>

<details>
<summary>Hint 2</summary>
Can you use doubling? 8 x 7 = 8 x 4 + 8 x 2 + 8 x 1.
</details>

<details>
<summary>Hint 3</summary>
Think about it like binary: multiply by powers of 2 using bit shifts.
</details>

<details>
<summary>Hint 4</summary>
Recurse on the smaller number. If even: multiply(a, b/2) << 1. If odd: add one more 'a'.
</details>
