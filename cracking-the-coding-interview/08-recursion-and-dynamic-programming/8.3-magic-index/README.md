# 8.3 Magic Index

## Problem Statement

A magic index in an array `A[0...n-1]` is defined to be an index such that `A[i] = i`. Given a **sorted array of distinct integers**, write a method to find a magic index, if one exists, in array A.

**Follow-up:** What if the values are not distinct?

## Examples

| Input | Output | Explanation |
|-------|--------|-------------|
| `[-40, -20, -1, 1, 2, 3, 5, 7, 9, 12, 13]` | 7 | A[7] = 7 |
| `[-10, -5, 2, 2, 2, 3, 4, 7, 9, 12, 13]` (non-distinct) | 2 | A[2] = 2 |

## Constraints

- Array is sorted in ascending order
- Values are integers (can be negative)
- For the base problem, values are distinct
- For the follow-up, values may repeat

## Complexity Targets

- **Time:** O(log n) for distinct values
- **Space:** O(log n) for recursion stack

---

## Hints

<details>
<summary>Hint 1</summary>

Brute force is O(n) -- just check every index. Can you do better given that the array is sorted?

</details>

<details>
<summary>Hint 2</summary>

Think binary search. If A[mid] > mid, which side can the magic index be on?

</details>

<details>
<summary>Hint 3</summary>

For distinct values: if A[mid] > mid, the magic index must be to the left (since values increase by at least 1 per index). If A[mid] < mid, the magic index must be to the right.

</details>

<details>
<summary>Hint 4</summary>

For non-distinct values, you can't eliminate a full half. But you can still skip some elements. If A[mid] < mid, the next possible magic index on the left is at index A[mid] (since values between A[mid] and mid can't equal their index). Similarly for the right side.

</details>
