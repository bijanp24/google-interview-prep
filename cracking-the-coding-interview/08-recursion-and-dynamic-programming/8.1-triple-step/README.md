# 8.1 Triple Step

## Problem Statement

A child is running up a staircase with **n** steps and can hop either **1 step**, **2 steps**, or **3 steps** at a time. Implement a method to count how many possible ways the child can run up the stairs.

## Examples

| Input | Output | Explanation |
|-------|--------|-------------|
| n = 1 | 1 | {1} |
| n = 2 | 2 | {1,1}, {2} |
| n = 3 | 4 | {1,1,1}, {1,2}, {2,1}, {3} |
| n = 4 | 7 | {1,1,1,1}, {1,1,2}, {1,2,1}, {2,1,1}, {2,2}, {1,3}, {3,1} |

## Constraints

- n is a positive integer
- Result can be very large -- consider overflow

## Complexity Targets

- **Time:** O(n)
- **Space:** O(1) optimal

---

## Hints

<details>
<summary>Hint 1</summary>

Think about the relationship between step n and the previous steps. How many ways can you arrive at step n?

</details>

<details>
<summary>Hint 2</summary>

f(n) = f(n-1) + f(n-2) + f(n-3). Why? Because the child could have hopped to step n from step n-1 (1 hop), n-2 (2 hop), or n-3 (3 hop).

</details>

<details>
<summary>Hint 3</summary>

Pure recursion is O(3^n) due to overlapping subproblems. How can you optimize? Think about storing results you've already computed.

</details>

<details>
<summary>Hint 4</summary>

Memoization brings it to O(n) time and O(n) space. Can you do it with O(1) space? You only need the last three values at any point.

</details>
