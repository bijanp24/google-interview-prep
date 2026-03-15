# 8.6 Towers of Hanoi

## Problem Statement

In the classic problem of the Towers of Hanoi, you have **3 towers** and **N disks** of different sizes which can slide onto any tower. The puzzle starts with disks sorted in ascending order of size from top to bottom (i.e., each disk sits on top of an even larger one).

You have the following constraints:

1. Only one disk can be moved at a time.
2. A disk is slid off the top of one tower onto another tower.
3. A disk cannot be placed on top of a smaller disk.

Write a program to move the disks from the first tower to the last using **stacks**.

## Examples

| N (disks) | Total Moves | Sequence |
|-----------|-------------|----------|
| 1 | 1 | Move disk 1 from A to C |
| 2 | 3 | Disk 1: A->B, Disk 2: A->C, Disk 1: B->C |
| 3 | 7 | 7 moves total |

General formula: total moves = 2^n - 1

## Constraints

- Use stacks to represent towers
- Only the top disk of a stack can be moved
- A larger disk can never be placed on a smaller disk
- Total moves required = 2^n - 1

## Complexity Targets

- **Time:** O(2^n) -- this is optimal; every move is necessary
- **Space:** O(n) for recursion stack

---

## Hints

<details>
<summary>Hint 1</summary>

Think about moving n disks as a three-part process: move the top n-1 disks out of the way, move the bottom (largest) disk, then move the n-1 disks back on top.

</details>

<details>
<summary>Hint 2</summary>

Which tower is the "buffer"? It changes at each recursive level. When moving n disks from A to C, B is the buffer. But when moving n-1 disks from A to B, C becomes the buffer.

</details>

<details>
<summary>Hint 3</summary>

Base case: moving 1 disk is trivial -- just move it directly from the source tower to the target tower.

</details>

<details>
<summary>Hint 4</summary>

The recursion is: `move(n, source, buffer, target)` = `move(n-1, source, target, buffer)` + move bottom disk from source to target + `move(n-1, buffer, source, target)`.

</details>
